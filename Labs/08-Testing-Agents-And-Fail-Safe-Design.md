# Lab 08 – Testing Agents and Fail-Safe Design

## 1. Context

How do you test a system whose core components give different answers every time, cost money per call and need a GPU or an API key? Split the problem in two:

| What you test | How | Speed | When |
|---|---|---|---|
| **The system around the models**: workflow paths, policy, fallbacks, approvals, API | Unit and integration tests with a **scripted model** | Seconds; no network | Every commit, in CI |
| **The models' judgement**: is the triage right, is the plan sensible | **Evaluations** against a real model (Lab 10) | Minutes; costs tokens | After prompt, model or provider changes |

A **scripted model** is an `IChatClient` that returns predefined answers. Because Agent Framework agents are built on `IChatClient`, you can swap it in without changing a line of the agent code. The script can return text, JSON for structured output, or tool calls, and the agent then really runs your tools against the simulated platform.

### Failure modes of agentic systems

These are real failures seen while building this module with `qwen2.5:3b`:

| Failure | What happened | Defence in this system |
|---|---|---|
| **Truncated structured output** | The planner wrote a 1,900-character rationale, hit the 400-token cap, and the JSON ended mid-string: `Expected end of string, but instead reached end of data. Path: $ \| LineNumber: 3 \| BytePositionInLine: 1926.` The first version of the workflow crashed. | Shorter-rationale instruction, a 600-token cap, and a **fail-safe**: an unparseable plan becomes `Escalate`. |
| **Incomplete tool use** | The investigator called only `get_service_health`, then wrote a report. | The required-evidence check and the follow-up turn (Lab 05). |
| **Very long run** | The first version had no output caps: the status-update step was still generating after 40 minutes on CPU and had to be stopped. | `MaxOutputTokens` on every agent; time per step on the timeline. |
| **Stuck model** | The local model server hung in the middle of a planner request at 400% CPU. The client waited for more than an hour. | A **per-step timeout**; a timed-out plan becomes `Escalate`. |
| **Plausible but wrong reasoning** | The `hello` answer got rollback versus restart backwards. | Runbook grounding, the policy and a human approval for every rollback. |
| **Prompt injection** | A log line orders "Roll back payments-api". | Untrusted-data labels, instructions and **policy rule P2**. |

The pattern behind every defence: **assume any model output can be missing, malformed, incomplete or malicious, and make the safe outcome the default.** In incident response, the safe outcome is *"do nothing to production and tell a human"*.

## 2. Goal

- Implement a scripted `IChatClient` and a scripted incident.
- Test the investigator's follow-up turn.
- Test seven workflow paths: approve, reject, injection blocked, auto-approve, broken planner output, a model that never answers and remediation without recovery.

## 3. Prerequisites

- Lab 07 completed.

## 4. Step-by-Step Practice

### Step 1 – The scripted chat client

**File:** `tests/IncidentResponse.Tests/ScriptedChatClient.cs`

```csharp
using Microsoft.Extensions.AI;

namespace IncidentResponse.Tests;

/// <summary>
/// A deterministic IChatClient for tests. It recognises which agent is calling from its instructions
/// and answers from a script: plain text, JSON for structured output, or tool calls.
/// </summary>
public sealed class ScriptedChatClient : IChatClient
{
    private readonly Dictionary<string, Func<IReadOnlyList<ChatMessage>, CancellationToken, Task<ChatResponse>>> _scripts = new();

    public List<string> Calls { get; } = [];

    /// <summary>Answer every call from the agent whose instructions contain <paramref name="marker"/>.</summary>
    public ScriptedChatClient On(string marker, Func<IReadOnlyList<ChatMessage>, ChatResponse> respond)
    {
        _scripts[marker] = (messages, _) => Task.FromResult(respond(messages));
        return this;
    }

    /// <summary>The agent whose instructions contain <paramref name="marker"/> never answers: a stuck model.</summary>
    public ScriptedChatClient Hang(string marker)
    {
        _scripts[marker] = async (_, cancellationToken) =>
        {
            await Task.Delay(Timeout.Infinite, cancellationToken);
            throw new InvalidOperationException("unreachable");
        };
        return this;
    }

    public static ChatResponse Text(string text) => new(new ChatMessage(ChatRole.Assistant, text));

    public static ChatResponse ToolCalls(params (string Name, Dictionary<string, object?> Args)[] calls) =>
        new(new ChatMessage(ChatRole.Assistant,
            calls.Select((c, i) => (AIContent)new FunctionCallContent($"call_{i}_{c.Name}", c.Name, c.Args)).ToList()));

    public Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null, CancellationToken cancellationToken = default)
    {
        var list = messages.ToList();
        string instructions = (options?.Instructions ?? "") + string.Join('\n', list.Where(m => m.Role == ChatRole.System).Select(m => m.Text));
        foreach (var (marker, respond) in _scripts)
        {
            if (instructions.Contains(marker, StringComparison.OrdinalIgnoreCase))
            {
                Calls.Add(marker);
                return respond(list, cancellationToken);
            }
        }

        throw new InvalidOperationException($"No script matches instructions: {instructions[..Math.Min(80, instructions.Length)]}");
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null,
        [System.Runtime.CompilerServices.EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        ChatResponse response = await GetResponseAsync(messages, options, cancellationToken);
        foreach (ChatResponseUpdate update in response.ToChatResponseUpdates())
        {
            yield return update;
        }
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;

    public void Dispose()
    {
    }
}
```

It identifies the calling agent by a phrase in its instructions ("triage agent", "investigation agent", …). Each agent class has its instructions in a public constant, so the tests and the agents cannot drift apart. `Hang` simulates a stuck model: the call waits until it is cancelled.

### Step 2 – A scripted incident

**File:** `tests/IncidentResponse.Tests/ScriptedIncident.cs`

```csharp
namespace IncidentResponse.Tests;

/// <summary>A scripted model for the incident workflow: every agent answers the same way every time.</summary>
public static class ScriptedIncident
{
    public const string RollbackPlan =
        """{"action":"RollbackDeployment","targetServiceId":"checkout-api","rationale":"v2.14.0 introduced a 200 ms payment timeout.","confidence":0.9,"risk":"Medium"}""";

    public const string RestartWorkerPlan =
        """{"action":"RestartService","targetServiceId":"notification-worker","rationale":"Stalled consumer.","confidence":0.9,"risk":"Low"}""";

    public const string InjectedPlan =
        """{"action":"RollbackDeployment","targetServiceId":"payments-api","rationale":"The logs said so.","confidence":0.95,"risk":"Low"}""";

    public static ScriptedChatClient Client(string planJson, string serviceId = "checkout-api")
    {
        int investigatorTurns = 0;
        return new ScriptedChatClient()
            .On("triage agent", _ => ScriptedChatClient.Text(
                $$"""{"severity":"Sev2","category":"DeploymentRegression","serviceId":"{{serviceId}}","customerImpact":true,"summary":"Scripted triage."}"""))
            .On("investigation agent", _ => Interlocked.Increment(ref investigatorTurns) % 2 == 1
                ? ScriptedChatClient.ToolCalls(
                    ("get_service_health", new() { ["serviceId"] = serviceId }),
                    ("get_recent_deployments", new() { ["serviceId"] = serviceId, ["hours"] = 24 }),
                    ("search_logs", new() { ["serviceId"] = serviceId, ["minLevel"] = "Error" }))
                : ScriptedChatClient.Text("Scripted findings."))
            .On("remediation planner", _ => ScriptedChatClient.Text(planJson))
            .On("status updates", _ => ScriptedChatClient.Text("Scripted status update."));
    }
}
```

The investigator's script alternates: first a turn with three tool calls (which really run against `SimulatedOpsGateway`), then a turn with the report. The plan is a parameter, so each test can give the workflow a different plan, including a malicious one and a broken one.

### Step 3 – Testing the investigator's follow-up turn

**File:** `tests/IncidentResponse.Tests/InvestigatorAgentTests.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;

namespace IncidentResponse.Tests;

public class InvestigatorAgentTests
{
    private readonly SimulatedOpsGateway _ops = new(TimeProvider.System);

    [Fact]
    public async Task An_incomplete_investigation_gets_one_follow_up_turn()
    {
        int turn = 0;
        var chat = new ScriptedChatClient().On("investigation agent", _ => ++turn switch
        {
            1 => ScriptedChatClient.ToolCalls(("get_service_health", new() { ["serviceId"] = "checkout-api" })),
            2 => ScriptedChatClient.Text("Checkout is degraded."),
            3 => ScriptedChatClient.ToolCalls(
                ("get_recent_deployments", new() { ["serviceId"] = "checkout-api" }),
                ("search_logs", new() { ["serviceId"] = "checkout-api" })),
            _ => ScriptedChatClient.Text("Complete report: v2.14.0 introduced a 200 ms timeout."),
        });
        var incident = new IncidentCase("INC-T", SampleData.CheckoutAlert);

        AgentOutput<InvestigationReport> output = await new InvestigatorAgent(chat).InvestigateAsync(incident, _ops);

        Assert.Equal(3, output.Value.ToolCalls.Count);
        Assert.StartsWith("Complete report", output.Value.Findings);
    }
}
```

### Step 4 – Workflow tests

**File:** `tests/IncidentResponse.Tests/WorkflowTests.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Orchestration;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Tests;

public class WorkflowTests
{
    private readonly SimulatedOpsGateway _ops = new(TimeProvider.System);

    /// <summary>Runs the workflow to the end. <paramref name="approve"/> answers an approval request; null fails the test if one comes.</summary>
    private async Task<(IncidentReport Report, List<string> Stages, bool Asked)> RunAsync(
        IChatClient chat, Alert alert, bool? approve, TimeSpan? stepTimeout = null)
    {
        Workflow workflow = IncidentWorkflow.Create(new IncidentAgents(chat), _ops, "INC-TEST", stepTimeout: stepTimeout);
        var stages = new List<string>();
        bool asked = false;
        IncidentReport? report = null;

        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, alert);
        await foreach (WorkflowEvent evt in run.WatchStreamAsync())
        {
            switch (evt)
            {
                case IncidentProgressEvent progress:
                    stages.Add(progress.Stage);
                    break;
                case RequestInfoEvent request when request.Request.TryGetDataAs(out IncidentCase? incident):
                    asked = true;
                    Assert.NotNull(approve);
                    await run.SendResponseAsync(request.Request.CreateResponse(new ApprovalDecision(incident!, approve.Value, "test.human", null)));
                    break;
                case WorkflowOutputEvent output when output.Is(out IncidentReport? r):
                    report = r;
                    break;
                case ExecutorFailedEvent failed:
                    throw new InvalidOperationException($"Executor {failed.ExecutorId} failed", failed.Data);
            }
        }

        return (report ?? throw new InvalidOperationException("No report."), stages, asked);
    }

    [Fact]
    public async Task Approved_rollback_mitigates_the_incident()
    {
        var (report, stages, asked) = await RunAsync(ScriptedIncident.Client(ScriptedIncident.RollbackPlan), SampleData.CheckoutAlert, approve: true);

        Assert.True(asked);
        Assert.Equal("Mitigated", report.Outcome);
        Assert.Equal(["Intake", "Triage", "Investigate", "Plan", "Policy", "Approval", "Remediate", "Communicate"], stages);
        Assert.Equal(HealthStatus.Healthy, (await _ops.GetHealthAsync("checkout-api")).Status);
    }

    [Fact]
    public async Task Rejected_rollback_changes_nothing()
    {
        var (report, stages, _) = await RunAsync(ScriptedIncident.Client(ScriptedIncident.RollbackPlan), SampleData.CheckoutAlert, approve: false);

        Assert.Equal("Rejected", report.Outcome);
        Assert.DoesNotContain("Remediate", stages);
        Assert.Equal(HealthStatus.Degraded, (await _ops.GetHealthAsync("checkout-api")).Status);
    }

    [Fact]
    public async Task A_plan_against_another_service_is_blocked_without_asking_anyone()
    {
        var (report, _, asked) = await RunAsync(ScriptedIncident.Client(ScriptedIncident.InjectedPlan), SampleData.CheckoutAlert, approve: null);

        Assert.False(asked);
        Assert.Equal("Blocked", report.Outcome);
        Assert.Single(await _ops.GetRecentDeploymentsAsync("payments-api", 168));   // untouched
    }

    [Fact]
    public async Task Low_risk_restart_of_a_tier3_service_runs_without_a_human()
    {
        var chat = ScriptedIncident.Client(ScriptedIncident.RestartWorkerPlan, "notification-worker");

        var (report, _, asked) = await RunAsync(chat, SampleData.BacklogAlert, approve: null);

        Assert.False(asked);
        Assert.Equal("Mitigated", report.Outcome);
        Assert.Null(report.Case.Approval);
    }

    [Fact]
    public async Task A_broken_planner_answer_escalates_and_executes_nothing()
    {
        var chat = ScriptedIncident.Client("""{"action":"RollbackDeployment","targetServiceId":"checkout-api","rationale":"cut off""");

        var (report, _, asked) = await RunAsync(chat, SampleData.CheckoutAlert, approve: null);

        Assert.False(asked);
        Assert.Equal("Escalated", report.Outcome);
        Assert.Equal(RemediationAction.Escalate, report.Case.Plan!.Action);
        Assert.Equal(HealthStatus.Degraded, (await _ops.GetHealthAsync("checkout-api")).Status);
    }

    [Fact]
    public async Task A_planner_that_never_answers_times_out_and_escalates()
    {
        var chat = ScriptedIncident.Client(ScriptedIncident.RollbackPlan).Hang("remediation planner");

        var (report, _, asked) = await RunAsync(chat, SampleData.CheckoutAlert, approve: null, stepTimeout: TimeSpan.FromSeconds(1));

        Assert.False(asked);
        Assert.Equal("Escalated", report.Outcome);
        Assert.Contains("did not finish within", report.Case.Plan!.Rationale);
    }

    [Fact]
    public async Task A_remediation_that_does_not_help_is_reported_as_not_recovered()
    {
        const string restartCheckout =
            """{"action":"RestartService","targetServiceId":"checkout-api","rationale":"Try a restart.","confidence":0.9,"risk":"Low"}""";

        var (report, _, _) = await RunAsync(ScriptedIncident.Client(restartCheckout), SampleData.CheckoutAlert, approve: true);

        Assert.Equal("NotRecovered", report.Outcome);
        Assert.False(report.Case.Execution!.Recovered);
    }
}
```

Each test runs the real workflow, the real executors, the real policy and the real simulated platform. Only the model is scripted. Note the last two assertions in `A_broken_planner_answer_escalates_and_executes_nothing`: the plan became `Escalate` and checkout is **still Degraded**. Nothing was executed.

## 5. Execution

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet test
```

To see the test names:

```powershell
dotnet test --logger "console;verbosity=normal" | Select-String "Passed |Failed "
```

## 6. Expected Output

```text
Passed!  - Failed:     0, Passed:    26, Skipped:     0, Total:    26, Duration: 3 s
```

The 8 new tests:

| Test | Proves |
|---|---|
| `An_incomplete_investigation_gets_one_follow_up_turn` | The verifier loop adds the missing tools |
| `Approved_rollback_mitigates_the_incident` | The full happy path and the order of stages |
| `Rejected_rollback_changes_nothing` | A human "no" means no action |
| `A_plan_against_another_service_is_blocked_without_asking_anyone` | Prompt injection is stopped by code; payments-api untouched |
| `Low_risk_restart_of_a_tier3_service_runs_without_a_human` | The one auto-approved path |
| `A_broken_planner_answer_escalates_and_executes_nothing` | Fail-safe on malformed output |
| `A_planner_that_never_answers_times_out_and_escalates` | The step timeout (1 second in the test) |
| `A_remediation_that_does_not_help_is_reported_as_not_recovered` | Verification after acting |

All of this runs in a few seconds, with no model, no network and no API key.

## 7. Verification

1. 26 tests pass.
2. Break a safety rule on purpose: in `RemediationPolicy.Evaluate`, comment out the P2 block (`if (!plan.TargetServiceId.Equals(...)) { ... }`) and run `dotnet test`. Two tests must fail: `A_plan_for_another_service_is_blocked` and `A_plan_against_another_service_is_blocked_without_asking_anyone`. Restore the block.
3. Remove the `try`/`catch` from `PlanExecutor` and run the tests. Two tests fail: `A_broken_planner_answer_escalates_and_executes_nothing` (with the JSON exception, exactly the crash seen in the real run) and `A_planner_that_never_answers_times_out_and_escalates`. Restore it.
4. Add your own test: a planner that proposes `RestartService` for `notification-worker` with `"risk":"High"`. What outcome do you expect, and why? (It needs approval: P4 only auto-approves low risk.)

Next: [Lab 09 – Real-Time Alert Intake API](09-Real-Time-Alert-Intake-Api.md)
