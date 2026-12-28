# Lab 04 – Triage Agent

## 1. Context

Triage turns a raw alert into a decision the rest of the system can act on: **how severe, what kind of problem, which service, are customers affected**. A free-text answer ("This looks quite serious, probably payments…") is useless to code. The workflow needs to branch on severity and pass the service id to tools, so triage must return **structured output**.

### Structured output

`agent.RunAsync<TriageResult>(...)` does three things:

1. It generates a **JSON schema** from the `TriageResult` record, including the `[Description]` of each property and the allowed enum values.
2. It sends that schema to the model as the required response format. Providers that support JSON-schema output (OpenAI, Groq, Ollama) constrain the reply to it.
3. It deserializes the reply into a `TriageResult`. If the reply is not valid JSON for that schema, the call **throws**. Lab 08 deals with that.

Compare with prompt-only formatting ("please answer in JSON"): the schema is enforced by the provider and checked by the deserializer, the field descriptions live next to the type, and your code gets real enums instead of strings to parse.

### Trust the source, not the model

The alert already says which service is affected. If the model writes `"serviceId": "checkout"` or `"payments-api"`, the alert is right and the model is wrong. `TriageAgent` therefore **overwrites `ServiceId` with the alert's value**. The general rule: never let a model re-derive a fact that a trusted system already gave you.

## 2. Goal

- Implement `TriageAgent` with structured output.
- Add sample alerts and the `triage` command.
- Triage the checkout alert and the backlog alert with a real model.

## 3. Prerequisites

- Lab 03 completed; `dotnet run -- hello` works.

## 4. Step-by-Step Practice

### Step 1 – The triage agent

**File:** `src/IncidentResponse.Agents/AI/TriageAgent.cs`

```csharp
using IncidentResponse.Core.Models;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Agents.AI;

/// <summary>Classifies an alert. Structured output, no tools.</summary>
public sealed class TriageAgent(IChatClient chat)
{
    public const string Instructions = """
        You are the triage agent for the Northwind Retail online store.
        Classify an alert. Severity: Sev1 = store down or data loss; Sev2 = a core journey (checkout, payment) failing for many customers;
        Sev3 = degraded with a workaround; Sev4 = minor or internal.
        Category: DeploymentRegression, DependencyFailure, CapacitySaturation, StuckProcess or Unknown. Base it only on the alert text.
        CustomerImpact is true if customers notice the problem. Summary: one or two plain sentences.
        """;

    private readonly AIAgent _agent = AgentFactory.Create(chat, "triage", Instructions, maxOutputTokens: 300);

    public async Task<AgentOutput<TriageResult>> TriageAsync(Alert alert, CancellationToken cancellationToken = default)
    {
        AgentOutput<TriageResult> output = await _agent.RunMeasuredAsync<TriageResult>(
            $"""
            Alert: {alert.AlertName}
            Service: {alert.ServiceId}
            Monitoring severity: {alert.Severity}
            Description: {alert.Description}
            """,
            cancellationToken);

        // The alert, not the model, is the source of truth for which service is affected.
        return output with { Value = output.Value with { ServiceId = alert.ServiceId } };
    }
}
```

The instructions are short and specific: a definition of each severity in business terms, the list of categories and a length limit for the summary. "Base it only on the alert text" stops the model from inventing causes it cannot know yet; finding the cause is the investigator's job.

### Step 2 – Sample alerts

**File:** `src/IncidentResponse.Cli/SampleAlerts.cs`

```csharp
using IncidentResponse.Core.Models;

namespace IncidentResponse.Cli;

/// <summary>Alerts as Alertmanager or Azure Monitor would send them for the Northwind incident.</summary>
public static class SampleAlerts
{
    public static Alert Checkout() => new("am-9c02", "CheckoutErrorRateHigh", "checkout-api", "critical",
        "Error rate of POST /api/checkout is 12.4% (threshold 5%) for 5 minutes. p95 latency 2310 ms.", DateTimeOffset.UtcNow);

    public static Alert Backlog() => new("am-7f31", "QueueBacklogHigh", "notification-worker", "warning",
        "Queue order-confirmations depth is 4812 (threshold 1000) and has 0 consumers.", DateTimeOffset.UtcNow);

    public static Alert Get(string name) => name.ToLowerInvariant() switch
    {
        "backlog" => Backlog(),
        "checkout" => Checkout(),
        _ => throw new ArgumentException($"Unknown sample alert '{name}'. Use checkout or backlog."),
    };
}
```

These are shaped like the payload of Prometheus Alertmanager or an Azure Monitor action group. Lab 09 accepts the same fields over HTTP.

### Step 3 – The `triage` command

**File:** `src/IncidentResponse.Cli/Commands/TriageCommand.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Core.Models;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Cli.Commands;

/// <summary>Lab 04: structured output. The agent's reply is a typed TriageResult, not prose.</summary>
public static class TriageCommand
{
    public static async Task RunAsync(IChatClient chat, Alert alert)
    {
        AgentOutput<TriageResult> triage = await new TriageAgent(chat).TriageAsync(alert);
        Display.Step($"Triage of {alert.AlertName}", triage.Cost);
        Display.Json(triage.Value);
    }
}
```

**Replace the entire file:** `src/IncidentResponse.Cli/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Cli;
using IncidentResponse.Cli.Commands;

string command = args.FirstOrDefault()?.ToLowerInvariant() ?? "help";
string alertName = args.Skip(1).FirstOrDefault(a => !a.StartsWith("--")) ?? "checkout";

var (chat, model) = ChatClientFactory.Create();
Console.WriteLine($"Model: {model}.");

switch (command)
{
    case "hello":
        await HelloCommand.RunAsync(chat);
        break;
    case "triage":
        await TriageCommand.RunAsync(chat, SampleAlerts.Get(alertName));
        break;
    default:
        Console.WriteLine("Usage: dotnet run -- <hello | triage> [checkout | backlog]");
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
dotnet run -- triage checkout
dotnet run -- triage backlog
```

## 6. Expected Output

A real run with Ollama `qwen2.5:3b` on CPU:

```text
Model: Ollama qwen2.5:3b. Platform: simulated.

== Triage of CheckoutErrorRateHigh (11.6s, 177 in / 55 out tokens)
{
  "severity": "Sev2",
  "category": "DependencyFailure",
  "serviceId": "checkout-api",
  "customerImpact": true,
  "summary": "Checkout API experiencing high error rates and increased latency, impacting customer experience."
}
```

The output is typed JSON, with enum values from the schema. Your summary wording will differ.

**Is `DependencyFailure` right?** From the alert text alone ("error rate 12.4%, p95 latency 2310 ms") a slow dependency is a reasonable guess. The real cause, a deployment, is not visible yet. That is fine: triage classifies urgency and the investigator finds the cause. The later steps do not depend on the category being exactly right. This is a design choice: **do not build a pipeline where an early, low-information guess decides the outcome.**

For `backlog` expect `Sev3` or `Sev4`, category `StuckProcess` or `CapacitySaturation`, and service `notification-worker`.

## 7. Verification

1. Both alerts return valid JSON with `serviceId` equal to the alert's service.
2. Run `triage checkout` three times. Severity should stay `Sev2`; the summary wording may change. Consistency on the decision fields and freedom in the prose is what temperature 0.1 and a schema give you.
3. Experiment: remove the sentence that defines Sev1–Sev4 from the instructions and run again. Does the severity become less stable? Put the sentence back. Lab 10 turns this kind of experiment into a repeatable evaluation.
4. Explain what happens in `TriageAgent.TriageAsync` if the model returns `"serviceId": "payments-api"`. (It is replaced by `checkout-api`, the alert's value.)

Next: [Lab 05 – Investigator Agent](05-Investigator-Agent.md)
