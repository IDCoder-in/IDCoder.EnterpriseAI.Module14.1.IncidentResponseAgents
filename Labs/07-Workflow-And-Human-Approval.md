# Lab 07 – Workflow and Human Approval

## 1. Context

The `plan` command from Lab 06 chained the steps by hand. A production incident needs more:

- **branches** (auto-approved, needs approval, blocked);
- a **pause** that can last minutes while a human decides;
- **progress** that people can watch while the incident is handled;
- a guaranteed **ending** on every path, so that there is always a report.

There are two common ways to coordinate several agents:

| Style | How it works | Good for | Risk |
|---|---|---|---|
| **Agent-driven** (a manager agent hands work to other agents as tools) | A model decides the next step | Open-ended research, creative tasks | Unpredictable paths; hard to test, audit or guarantee approval |
| **Workflow-driven** (a graph in code) | Code decides the next step; agents do the work inside steps | Business processes with rules: incidents, approvals, onboarding | Less flexible, which here is exactly the point |

Incident response is a regulated business process, so this system uses a **workflow** (`Microsoft.Agents.AI.Workflows`). The agents still make every judgement call; the graph makes the control flow visible, testable and safe.

### Workflow concepts

| Concept | Type | In this system |
|---|---|---|
| **Executor** | `Executor<TIn, TOut>` | One step: receives a message, returns the next message. `TriageExecutor: Alert → IncidentCase`. |
| **Edge** | `AddEdge(a, b)` | Sends `a`'s output to `b`. |
| **Conditional edge** | `AddEdge<T>(a, b, condition)` | Sends the message only when the condition is true. Three edges leave `Policy`, one per outcome. |
| **Request port** | `RequestPort.Create<TRequest, TResponse>` | A step that asks the **outside world** for an answer. The run emits a `RequestInfoEvent` and waits; the host sends the response with `SendResponseAsync`. This is the human approval. |
| **Events** | `AddEventAsync`, `WatchStreamAsync` | Progress messages streamed to the host (`IncidentProgressEvent`). |
| **Output** | `YieldOutputAsync`, `WithOutputFrom` | The final `IncidentReport`. |

The workflow runs in **supersteps**: all executors that have messages run, their outputs are delivered, and then the next superstep starts. This makes runs deterministic and lets the framework checkpoint between steps. Durable workflows that survive restarts build on this (see Lab 10).

### The graph

```text
Triage ─► Investigate ─► Plan ─► Policy ─┬─ NeedsApproval ─► HumanApproval (request port) ─► ApplyDecision ─┬─ approved ─► Remediate ─► Communicate
                                         ├─ AutoApproved ───────────────────────────────────────────────────┼────────────► Remediate ─► Communicate
                                         └─ Blocked / NoAction ───────────────────────────────┐             └─ rejected ─────────────► Communicate
                                                                                              └──────────────────────────────────────► Communicate
```

Every path ends in `Communicate`, which writes a status update and yields the report. The **outcome** (`Mitigated`, `NotRecovered`, `Rejected`, `Blocked`, `Escalated`) is computed by code from the facts of the case, not by a model.

### Verify after acting

`RemediateExecutor` does not trust the action's own result: it reads the health again and marks the incident `Recovered` only if the service is Healthy. If a restart "succeeds" but errors continue, the outcome is `NotRecovered`, and a human takes over. Agents that report success without checking are among the most common failures in production agentic systems.

## 2. Goal

- Add the communications agent and the agent team.
- Implement the executors as thin adapters over the agent classes.
- Build the workflow graph with conditional edges and a request port for approval.
- Run the whole incident from the console, approving the rollback yourself.

## 3. Prerequisites

- Lab 06 completed.

## 4. Step-by-Step Practice

### Step 1 – The communications agent and the agent team

**File:** `src/IncidentResponse.Agents/AI/CommunicatorAgent.cs`

```csharp
using IncidentResponse.Core.Models;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Agents.AI;

/// <summary>Writes the status update from the facts of the case. Plain text, no tools.</summary>
public sealed class CommunicatorAgent(IChatClient chat)
{
    public const string Instructions = """
        You write incident status updates for engineering and support staff. Under 100 words, plain language.
        Start with customer impact, then what was found, what was done and the current state.
        Never include log text written by customers, stack traces or internal host names. Do not invent facts.
        """;

    private readonly AIAgent _agent = AgentFactory.Create(chat, "communicator", Instructions, maxOutputTokens: 300);

    public Task<AgentOutput<string>> WriteStatusUpdateAsync(IncidentCase incident, string outcome, CancellationToken cancellationToken = default) =>
        _agent.RunMeasuredAsync(
            $"""
            Write the status update for incident {incident.IncidentId} on {incident.Alert.ServiceId}. Outcome: {outcome}.
            Triage: {incident.Triage?.Severity}. {incident.Triage?.Summary}
            Plan: {incident.Plan?.Action} {incident.Plan?.TargetServiceId}. {incident.Plan?.Rationale}
            Policy: {incident.Policy?.Outcome}. {incident.Policy?.Reason}
            Approval: {(incident.Approval is null ? "not needed" : $"{(incident.Approval.Approved ? "approved" : "rejected")} by {incident.Approval.DecidedBy}")}
            Execution: {incident.Execution?.Message ?? "none"} Health now: {incident.Execution?.HealthAfter.Status.ToString() ?? "unchanged"}.
            """,
            cancellationToken);
}
```

The communicator receives *facts from the case*, not the raw logs. That is why the customer's injected text cannot end up in a status update sent to the whole company.

**File:** `src/IncidentResponse.Agents/AI/IncidentAgents.cs`

```csharp
using Microsoft.Extensions.AI;

namespace IncidentResponse.Agents.AI;

/// <summary>The team of specialist agents. Each has one job, narrow instructions and only the tools it needs.</summary>
public sealed class IncidentAgents(IChatClient chat)
{
    public TriageAgent Triage { get; } = new(chat);
    public InvestigatorAgent Investigator { get; } = new(chat);
    public PlannerAgent Planner { get; } = new(chat);
    public CommunicatorAgent Communicator { get; } = new(chat);
}
```

### Step 2 – The progress event

**File:** `src/IncidentResponse.Agents/Orchestration/IncidentProgressEvent.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

namespace IncidentResponse.Agents.Orchestration;

/// <summary>A step-by-step progress message from the workflow, streamed to consoles, APIs and timelines.</summary>
public sealed class IncidentProgressEvent(string incidentId, string stage, string message) : WorkflowEvent(message)
{
    public string IncidentId { get; } = incidentId;
    public string Stage { get; } = stage;
    public string Message { get; } = message;
}
```

> **Naming tip.** The folder and namespace are `Orchestration`, not `Workflow`. The framework has a type named `Workflow`; inside a namespace called `IncidentResponse.Agents.Workflow` the compiler would resolve `Workflow` to your namespace and report `CS0118: 'Workflow' is a namespace but is used like a type`.

### Step 3 – The executors

**File:** `src/IncidentResponse.Agents/Orchestration/IncidentExecutors.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Policy;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Agents.AI.Workflows;

namespace IncidentResponse.Agents.Orchestration;

internal static class Steps
{
    public static ValueTask ReportAsync(this IWorkflowContext context, IncidentCase incident, string stage, string message, CancellationToken cancellationToken) =>
        context.AddEventAsync(new IncidentProgressEvent(incident.IncidentId, stage, message), cancellationToken);

    /// <summary>
    /// Runs one model step with a time limit. A stuck or very slow model becomes a TimeoutException, which the
    /// executor handles like any other failed step. Cancellation of the whole run still propagates.
    /// </summary>
    public static async Task<T> WithTimeoutAsync<T>(Func<CancellationToken, Task<T>> step, TimeSpan timeout, CancellationToken cancellationToken)
    {
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
        cts.CancelAfter(timeout);
        try
        {
            return await step(cts.Token);
        }
        catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested)
        {
            throw new TimeoutException($"The step did not finish within {timeout.TotalMinutes:0.#} minutes.");
        }
    }
}

/// <summary>Alert -> new case with a triage result.</summary>
public sealed class TriageExecutor(TriageAgent agent, string incidentId, TimeSpan stepTimeout) : Executor<Alert, IncidentCase>("Triage")
{
    public override async ValueTask<IncidentCase> HandleAsync(Alert alert, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        var incident = new IncidentCase(incidentId, alert);
        await context.ReportAsync(incident, "Intake", $"Alert {alert.AlertName} ({alert.Severity}) for {alert.ServiceId}.", cancellationToken);

        TriageResult triage;
        try
        {
            AgentOutput<TriageResult> output = await Steps.WithTimeoutAsync(ct => agent.TriageAsync(alert, ct), stepTimeout, cancellationToken);
            triage = output.Value;
            await context.ReportAsync(incident, "Triage", $"{triage.Severity} {triage.Category}: {triage.Summary} ({output.Cost})", cancellationToken);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            // Fail safe: classify from the monitoring severity and let the rest of the workflow continue.
            triage = new TriageResult(alert.Severity == "critical" ? Severity.Sev2 : Severity.Sev3, IncidentCategory.Unknown,
                alert.ServiceId, alert.Severity == "critical", alert.Description);
            await context.ReportAsync(incident, "Triage", $"DEGRADED: the triage agent failed ({ex.Message}). Using {triage.Severity} from the alert.", cancellationToken);
        }

        return incident with { Triage = triage };
    }
}

/// <summary>Case -> case with findings, gathered with read-only tools.</summary>
public sealed class InvestigateExecutor(InvestigatorAgent agent, IOpsGateway ops, TimeSpan stepTimeout) : Executor<IncidentCase, IncidentCase>("Investigate")
{
    public override async ValueTask<IncidentCase> HandleAsync(IncidentCase incident, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        InvestigationReport report;
        try
        {
            AgentOutput<InvestigationReport> output = await Steps.WithTimeoutAsync(ct => agent.InvestigateAsync(incident, ops, cancellationToken: ct), stepTimeout, cancellationToken);
            report = output.Value;
            await context.ReportAsync(incident, "Investigate",
                $"{report.ToolCalls.Count} tool calls: {string.Join(", ", report.ToolCalls)} ({output.Cost})", cancellationToken);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            report = new InvestigationReport($"The investigation failed: {ex.Message}. No evidence was gathered.", [], false);
            await context.ReportAsync(incident, "Investigate", $"DEGRADED: {report.Findings}", cancellationToken);
        }

        return incident with { Investigation = report };
    }
}

/// <summary>Case -> case with a proposed remediation.</summary>
public sealed class PlanExecutor(PlannerAgent agent, TimeSpan stepTimeout) : Executor<IncidentCase, IncidentCase>("Plan")
{
    public override async ValueTask<IncidentCase> HandleAsync(IncidentCase incident, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        RemediationPlan plan;
        try
        {
            AgentOutput<RemediationPlan> output = await Steps.WithTimeoutAsync(ct => agent.PlanAsync(incident, ct), stepTimeout, cancellationToken);
            plan = output.Value;
            await context.ReportAsync(incident, "Plan",
                $"{plan.Action} {plan.TargetServiceId} (confidence {plan.Confidence:0.00}, risk {plan.Risk}): {plan.Rationale} ({output.Cost})", cancellationToken);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            // Fail safe: no plan means no action. Escalate to a human.
            plan = new RemediationPlan(RemediationAction.Escalate, incident.Alert.ServiceId, $"The planner failed: {ex.Message}", 0, RiskLevel.High);
            await context.ReportAsync(incident, "Plan", $"DEGRADED: the planner failed ({ex.Message}). Escalating.", cancellationToken);
        }

        return incident with { Plan = plan };
    }
}

/// <summary>Case -> case with a policy decision. Deterministic code: no model involved.</summary>
public sealed class PolicyExecutor(IOpsGateway ops) : Executor<IncidentCase, IncidentCase>("Policy")
{
    public override async ValueTask<IncidentCase> HandleAsync(IncidentCase incident, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        PolicyDecision decision = await RemediationPolicy.EvaluateAsync(incident, ops, cancellationToken);
        await context.ReportAsync(incident, "Policy", $"{decision.Outcome}: {decision.Reason}", cancellationToken);
        return incident with { Policy = decision };
    }
}

/// <summary>The human's answer from the approval port -> case with an approval record.</summary>
public sealed class ApplyDecisionExecutor(TimeProvider time) : Executor<ApprovalDecision, IncidentCase>("ApplyDecision")
{
    public override async ValueTask<IncidentCase> HandleAsync(ApprovalDecision decision, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        var record = new ApprovalRecord(decision.Approved, decision.DecidedBy, decision.Comment, time.GetUtcNow());
        IncidentCase incident = decision.Case with { Approval = record };
        await context.ReportAsync(incident, "Approval",
            $"{(record.Approved ? "Approved" : "Rejected")} by {record.DecidedBy}{(record.Comment is null ? "." : $": {record.Comment}")}", cancellationToken);
        return incident;
    }
}

/// <summary>Case -> case with the execution result: act, then verify with a fresh health reading.</summary>
public sealed class RemediateExecutor(IOpsGateway ops) : Executor<IncidentCase, IncidentCase>("Remediate")
{
    public override async ValueTask<IncidentCase> HandleAsync(IncidentCase incident, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        RemediationPlan plan = incident.Plan!;
        string approvedBy = incident.Approval?.DecidedBy ?? "policy (auto-approved)";
        HealthSnapshot before = await ops.GetHealthAsync(plan.TargetServiceId, cancellationToken);
        ExecutionResult result;

        try
        {
            OperationResult operation = plan.Action switch
            {
                RemediationAction.RollbackDeployment => await ops.RollbackDeploymentAsync(plan.TargetServiceId, plan.Rationale, approvedBy, cancellationToken),
                RemediationAction.RestartService => await ops.RestartServiceAsync(plan.TargetServiceId, plan.Rationale, approvedBy, cancellationToken),
                _ => throw new OpsException($"{plan.Action} is not an executable action."),
            };

            // Do not trust the action's own report: read the health again.
            HealthSnapshot after = await ops.GetHealthAsync(plan.TargetServiceId, cancellationToken);
            result = new ExecutionResult(true, operation.Message, before, after, after.Status == HealthStatus.Healthy);
        }
        catch (OpsException ex)
        {
            result = new ExecutionResult(false, ex.Message, before, before, false);
        }

        await context.ReportAsync(incident, "Remediate",
            $"{result.Message} Health {before.Status} {before.ErrorRatePercent}% -> {result.HealthAfter.Status} {result.HealthAfter.ErrorRatePercent}%." +
            (result.Recovered ? " Recovered." : " NOT recovered: a human must take over."), cancellationToken);
        return incident with { Execution = result };
    }
}

/// <summary>Case -> the final report with a status update. Every path through the workflow ends here.</summary>
[YieldsOutput(typeof(IncidentReport))]
public sealed class CommunicateExecutor(CommunicatorAgent agent, TimeSpan stepTimeout) : Executor<IncidentCase>("Communicate")
{
    public override async ValueTask HandleAsync(IncidentCase incident, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        string outcome = Outcome(incident);
        string statusUpdate;
        try
        {
            AgentOutput<string> output = await Steps.WithTimeoutAsync(ct => agent.WriteStatusUpdateAsync(incident, outcome, ct), stepTimeout, cancellationToken);
            statusUpdate = output.Value;
            await context.ReportAsync(incident, "Communicate", $"Outcome {outcome}. Status update drafted ({output.Cost}).", cancellationToken);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            // Fail safe: a plain template is better than no update at all.
            statusUpdate = $"{incident.IncidentId} ({incident.Alert.ServiceId}): {outcome}. {incident.Execution?.Message ?? incident.Policy?.Reason}";
            await context.ReportAsync(incident, "Communicate", $"DEGRADED: the communications agent failed ({ex.Message}). Template used.", cancellationToken);
        }

        await context.YieldOutputAsync(new IncidentReport(incident.IncidentId, outcome, statusUpdate, incident), cancellationToken);
    }

    /// <summary>The outcome comes from the facts of the case, not from a model.</summary>
    public static string Outcome(IncidentCase incident) => incident switch
    {
        { Execution.Recovered: true } => "Mitigated",
        { Execution: not null } => "NotRecovered",
        { Approval.Approved: false } => "Rejected",
        { Policy.Outcome: PolicyOutcome.Blocked } => "Blocked",
        _ => "Escalated",
    };
}
```

Read the `try`/`catch` blocks carefully. Every model step has a **fail-safe fallback**:

- If triage fails, the severity comes from the monitoring system.
- If investigation fails, the report says that no evidence was gathered.
- If planning fails, the plan becomes **Escalate with confidence 0**, which the policy turns into "a human takes over".
- If the status update fails, a template is used.

Every model step also runs under a **time limit** (`Steps.WithTimeoutAsync`, 10 minutes by default). A stuck model becomes a `TimeoutException` and takes the same fallback path. That limit exists because it was needed: while this module was being built, a local model server hung mid-request, and without the limit the incident waited for more than an hour.

The run always ends with a report and never executes an action that did not come from a valid plan. Lab 08 tests this with a broken model answer and with a model that never answers.

### Step 4 – The workflow

**File:** `src/IncidentResponse.Agents/Orchestration/IncidentWorkflow.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Agents.AI.Workflows;

namespace IncidentResponse.Agents.Orchestration;

/// <summary>
/// Triage -> Investigate -> Plan -> Policy -+-> (NeedsApproval) HumanApproval -> ApplyDecision -+-> Remediate -> Communicate
///                                          +-> (AutoApproved) ------------------------------------+
///                                          +-> (Blocked / NoAction) -----------------------------------------------> Communicate
/// </summary>
public static class IncidentWorkflow
{
    public const string ApprovalPortId = "HumanApproval";

    /// <summary>The longest one model step may take. Generous for local CPU models; use about 1 minute with a cloud provider.</summary>
    public static readonly TimeSpan DefaultStepTimeout = TimeSpan.FromMinutes(10);

    public static Workflow Create(IncidentAgents agents, IOpsGateway ops, string incidentId, TimeProvider? time = null, TimeSpan? stepTimeout = null)
    {
        TimeSpan timeout = stepTimeout ?? DefaultStepTimeout;
        var triage = new TriageExecutor(agents.Triage, incidentId, timeout);
        var investigate = new InvestigateExecutor(agents.Investigator, ops, timeout);
        var plan = new PlanExecutor(agents.Planner, timeout);
        var policy = new PolicyExecutor(ops);
        var approval = RequestPort.Create<IncidentCase, ApprovalDecision>(ApprovalPortId);
        var applyDecision = new ApplyDecisionExecutor(time ?? TimeProvider.System);
        var remediate = new RemediateExecutor(ops);
        var communicate = new CommunicateExecutor(agents.Communicator, timeout);

        return new WorkflowBuilder(triage)
            .WithName("incident-response")
            .AddEdge(triage, investigate)
            .AddEdge(investigate, plan)
            .AddEdge(plan, policy)
            .AddEdge<IncidentCase>(policy, approval, c => c!.Policy!.Outcome == PolicyOutcome.NeedsApproval)
            .AddEdge<IncidentCase>(policy, remediate, c => c!.Policy!.Outcome == PolicyOutcome.AutoApproved)
            .AddEdge<IncidentCase>(policy, communicate, c => c!.Policy!.Outcome is PolicyOutcome.Blocked or PolicyOutcome.NoAction)
            .AddEdge(approval, applyDecision)
            .AddEdge<IncidentCase>(applyDecision, remediate, c => c!.Approval!.Approved)
            .AddEdge<IncidentCase>(applyDecision, communicate, c => !c!.Approval!.Approved)
            .AddEdge(remediate, communicate)
            .WithOutputFrom(communicate)
            .Build();
    }
}
```

- `RequestPort.Create<IncidentCase, ApprovalDecision>("HumanApproval")`: the port receives the case and waits for an `ApprovalDecision`.
- The conditions are lambdas over the message. Exactly one of the three `Policy` edges matches each outcome.
- A new workflow is built per incident, so the executors (which hold the incident id) are never shared between runs.
- `stepTimeout` defaults to 10 minutes, which suits a CPU model. With a cloud provider, one minute is plenty: pass `stepTimeout: TimeSpan.FromMinutes(1)`.

### Step 5 – The `run` command

**File:** `src/IncidentResponse.Cli/Commands/RunCommand.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Orchestration;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Agents.AI.Workflows;

namespace IncidentResponse.Cli.Commands;

/// <summary>Lab 07: the whole workflow, streamed, with a human approval at the console.</summary>
public static class RunCommand
{
    public static async Task RunAsync(IncidentAgents agents, IOpsGateway ops, Alert alert)
    {
        Workflow workflow = IncidentWorkflow.Create(agents, ops, $"INC-{Random.Shared.Next(3000, 9999)}");

        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, alert);
        await foreach (WorkflowEvent evt in run.WatchStreamAsync())
        {
            switch (evt)
            {
                case IncidentProgressEvent progress:
                    Console.WriteLine($"[{DateTime.Now:HH:mm:ss}] {progress.Stage,-12} {progress.Message}");
                    break;

                case RequestInfoEvent request when request.Request.TryGetDataAs(out IncidentCase? incident):
                    ApprovalDecision decision = AskHuman(incident!);
                    await run.SendResponseAsync(request.Request.CreateResponse(decision));
                    break;

                case WorkflowOutputEvent output when output.Is(out IncidentReport? report):
                    Console.ForegroundColor = ConsoleColor.Green;
                    Console.WriteLine($"\n=== {report!.IncidentId}: {report.Outcome} ===");
                    Console.ResetColor();
                    Console.WriteLine(report.StatusUpdate);
                    break;

                case ExecutorFailedEvent failed:
                    Console.WriteLine($"Step {failed.ExecutorId} failed: {failed.Data?.Message}");
                    break;

                case WorkflowErrorEvent error:
                    Console.WriteLine($"Workflow error: {error.Exception?.Message}");
                    break;
            }
        }
    }

    private static ApprovalDecision AskHuman(IncidentCase incident)
    {
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"\nAPPROVAL NEEDED for {incident.IncidentId}: {incident.Plan!.Action} {incident.Plan.TargetServiceId}");
        Console.WriteLine($"  Rationale:  {incident.Plan.Rationale}");
        Console.WriteLine($"  Confidence: {incident.Plan.Confidence:0.00}, risk {incident.Plan.Risk}");
        Console.WriteLine($"  Policy:     {incident.Policy!.Reason}");
        Console.Write("  Type your name to approve, or press Enter to reject: ");
        Console.ResetColor();

        string? name = Console.ReadLine()?.Trim();
        return string.IsNullOrEmpty(name)
            ? new ApprovalDecision(incident, false, "on-call engineer", "Rejected at the console.")
            : new ApprovalDecision(incident, true, name, null);
    }
}
```

`RunStreamingAsync` starts the run, and `WatchStreamAsync` yields events as they happen. When the `RequestInfoEvent` arrives, the console asks you, and `SendResponseAsync` resumes the run with your decision.

**Replace the entire file:** `src/IncidentResponse.Cli/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Cli;
using IncidentResponse.Cli.Commands;
using IncidentResponse.Core.Operations;

string command = args.FirstOrDefault()?.ToLowerInvariant() ?? "help";
string alertName = args.Skip(1).FirstOrDefault(a => !a.StartsWith("--")) ?? "checkout";

var (chat, model) = ChatClientFactory.Create();
IOpsGateway ops = new SimulatedOpsGateway(TimeProvider.System);
Console.WriteLine($"Model: {model}. Platform: simulated.");

switch (command)
{
    case "hello":
        await HelloCommand.RunAsync(chat);
        break;
    case "triage":
        await TriageCommand.RunAsync(chat, SampleAlerts.Get(alertName));
        break;
    case "investigate":
        await InvestigateCommand.RunAsync(chat, ops, SampleAlerts.Get(alertName));
        break;
    case "plan":
        await PlanCommand.RunAsync(chat, ops, SampleAlerts.Get(alertName));
        break;
    case "run":
        await RunCommand.RunAsync(new IncidentAgents(chat), ops, SampleAlerts.Get(alertName));
        break;
    default:
        Console.WriteLine("Usage: dotnet run -- <hello | triage | investigate | plan | run> [checkout | backlog]");
        break;
}
```

## 5. Execution

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet build
```

```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse\src\IncidentResponse.Cli
dotnet run -- run checkout
```

When asked, type your name and press Enter to approve. Then run the backlog incident, which needs no human if the policy auto-approves it:

```powershell
dotnet run -- run backlog
```

## 6. Expected Output

A real run of `run checkout` with Ollama `qwen2.5:3b` on CPU, approved by `sam.lead`:

```text
Model: Ollama qwen2.5:3b. Platform: simulated.
[22:10:50] Intake       Alert CheckoutErrorRateHigh (critical) for checkout-api.
[22:11:00] Triage       Sev2 DependencyFailure: Checkout API error rate is high (12.4%) and exceeds the threshold, causing degraded performance and potential customer dissatisfaction. (10.0s, 177 in / 66 out tokens)
[22:13:56] Investigate  3 tool calls: get_service_health(checkout-api), get_recent_deployments(checkout-api, 24h), search_logs(checkout-api, Error) (175.2s, 2686 in / 344 out tokens)
[22:14:52] Plan         RollbackDeployment checkout-api (confidence 0.90, risk High): The recent deployment to checkout-api introduced an async retry policy, leading to frequent 'PaymentAuthorizationTimeout' errors and degraded performance, as indicated by the high error rate and latency issues in logs and service health checks. The runbook recommends rolling back if the deployment is the cause of the errors, as it was made 60 minutes ago and aligns with the error spike observed in logs and service health checks. The error rate and latency issues could be related to the new retry policy introduced in the deployment DEP-7781, which was made on 2026-12-28T16:14:50.6384677+00:00. The runbook also states not to touch checkout-api if payments-api or inventory-service is unhealthy, which is not the case here. (56.9s, 546 in / 218 out tokens)
[22:14:52] Policy       NeedsApproval: RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.

APPROVAL NEEDED for INC-6041: RollbackDeployment checkout-api
  Rationale:  The recent deployment to checkout-api introduced an async retry policy, leading to frequent 'PaymentAuthorizationTimeout' errors and degraded performance, as indicated by the high error rate and latency issues in logs and service health checks. The runbook recommends rolling back if the deployment is the cause of the errors, as it was made 60 minutes ago and aligns with the error spike observed in logs and service health checks. The error rate and latency issues could be related to the new retry policy introduced in the deployment DEP-7781, which was made on 2026-12-28T16:14:50.6384677+00:00. The runbook also states not to touch checkout-api if payments-api or inventory-service is unhealthy, which is not the case here.
  Confidence: 0.90, risk High
  Policy:     RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.
  Type your name to approve, or press Enter to reject: [22:14:52] Approval     Approved by sam.lead.
[22:14:52] Remediate    checkout-api rolled back from 2.14.0 to 2.13.4 (DEP-7801). Health Degraded 12.4% -> Healthy 0.4%. Recovered.
[22:15:27] Communicate  Outcome Mitigated. Status update drafted (34.3s, 374 in / 128 out tokens).

=== INC-6041: Mitigated ===
Status Update for INC-6041:

Customer Impact: Checkout API error rate is high (12.4%), causing degraded performance and potential customer dissatisfaction.

What was found: Recent deployment to checkout-api introduced an async retry policy, leading to frequent 'PaymentAuthorizationTimeout' errors and high error rate, as seen in logs and service health checks.

What was done: RollbackDeployment of checkout-api from 2.14.0 to 2.13.4 (DEP-7801) has been executed. The current state: Health is now healthy. Approval: Approved by sam.lead.
```

And `run backlog`:

```text
Model: Ollama qwen2.5:3b. Platform: simulated.
[22:15:30] Intake       Alert QueueBacklogHigh (warning) for notification-worker.
[22:15:44] Triage       Sev3 CapacitySaturation: The notification-worker service is experiencing a high queue backlog, with a depth of 4812, which exceeds the threshold of 1000 and has no consumers, leading to degraded performance and potential customer impact. (14.0s, 166 in / 87 out tokens)
[22:17:16] Investigate  3 tool calls: get_service_health(notification-worker), get_recent_deployments(notification-worker, 24h), search_logs(notification-worker, Error) (92.7s, 1503 in / 344 out tokens)
[22:17:57] Plan         RestartService notification-worker (confidence 0.90, risk Low): get_service_health shows degraded status with high queue backlog and no consumers, indicating a stuck process in the consumer channel. RestartService per runbook recommendation for 'Consumer channel closed' with zero consumers condition. Rollback not needed as per get_recent_deployments and runbook guidance. Confidence: 0.9 (agreed with runbook). (40.5s, 543 in / 113 out tokens)
[22:17:57] Policy       AutoApproved: Low-risk restart of Tier 3 service notification-worker with high confidence.
[22:17:57] Remediate    notification-worker restarted. Health Degraded 2% -> Healthy 0%. Recovered.
[22:18:20] Communicate  Outcome Mitigated. Status update drafted (22.6s, 255 in / 82 out tokens).

=== INC-3715: Mitigated ===
Incident INC-3715 on notification-worker is resolved. The service had a high queue backlog of 4812, exceeding the threshold and without any consumers, causing performance issues and potential customer impact.

Plan was to restart the service. After restarting, the service is now healthy with a normal queue depth and active consumers. No further action needed as the service is back to normal operation.
```

Read the checkout run as the approver would:

- **The evidence is right; the rationale is not entirely.** The plan correctly links DEP-7781 and the 200 ms retry policy to the errors. It also gets a detail wrong: "made 60 minutes ago". The deployment was 26 minutes old; the model mixed up the runbook's "last 60 minutes" window with the actual age. It is longer than the 60 words asked for, too. An approver must check the evidence (the investigation's tool calls), not trust the prose. In a production approval card, show the evidence next to the rationale.
- **Soft fields vary.** The same incident got `risk Low` in Lab 06 and `risk High` here. The policy does not care, because every rollback needs approval. **Never let a high-impact decision depend on a field the model fills in inconsistently.**
- **The backlog incident needed no human.** Rule P4 auto-approved a low-risk Tier 3 restart, and the timeline records that the policy, not a person, allowed it.

What to check:

- the timeline shows every stage with its cost, and the policy line costs nothing;
- the checkout rollback **waited for you**, and the health went `Degraded 12.4% → Healthy 0.4%`;
- the final outcome comes from the facts (`Mitigated` only when the fresh health reading is Healthy).

With a small local model, individual runs can take a different path, for example an escalation because the planner's answer could not be parsed. That is the fail-safe working; Lab 08 explains it.

## 7. Verification

1. `run checkout` pauses for approval, and approving it ends with `Mitigated`.
2. Run it again and press Enter without a name to **reject**. The outcome is `Rejected`, there is no `Remediate` line, and checkout stays Degraded.
3. Find the three `Policy` edges in `IncidentWorkflow` and say which one each outcome takes.
4. Explain why the approval is a request port and not a question in the planner's prompt. (Only a request port guarantees that execution cannot continue without an external answer. A prompt can be ignored or manipulated.)

Next: [Lab 08 – Testing Agents and Fail-Safe Design](08-Testing-Agents-And-Fail-Safe-Design.md)
