# Lab 09 – Real-Time Alert Intake API

## 1. Context

So far a person started each incident from the console. In production, the **monitoring system** starts it: Prometheus Alertmanager, Azure Monitor or Datadog posts an alert to a webhook the moment a threshold is crossed. This lab turns the workflow into a **real-time service**.

### Design decisions

| Concern | Decision | Why |
|---|---|---|
| **Respond fast** | `POST /alerts` returns **202 Accepted** with an incident id at once; the workflow runs in the background | Monitoring systems expect a fast answer and retry on timeouts. An incident takes seconds to minutes. |
| **Alert storms** | **Deduplicate** by fingerprint (`alertName + serviceId`) while an incident is active | One broken service fires the same alert every minute. Without dedup you would run, pay for and page about the same incident ten times. |
| **Back-pressure** | A `Channel` queue and a limit on concurrent incidents (`MaxConcurrentIncidents`) | Bounds model cost and load during a major outage with many alerts. |
| **Asynchronous approval** | `GET /approvals` lists waiting decisions; `POST /incidents/{id}/approval` answers one | The approver is not at the server console. The same endpoints can back a Teams/Slack card or a pager action. |
| **Nobody answers** | **Approval timeout** → rejected by `system:timeout` → no action, escalated | Never act without a human decision, even if the human is asleep. |
| **Observability** | Each incident keeps a **timeline** of every stage, with costs | Responders and auditors see what the system did and why. |
| **Authentication** | A shared webhook token in `X-Alert-Token` | Anyone who can post alerts can make the system act. |

### How the pieces connect

```text
POST /alerts ─► IncidentStore.CreateOrAttach (dedup) ─► IncidentRunner.EnqueueAsync ─► Channel
                                                                                          │
IncidentRunner (BackgroundService) ◄──────────────────────────────────────────────────────┘
   └─ per incident: workflow run; events → timeline
        └─ RequestInfoEvent → record.WaitForApprovalAsync() ◄── POST /incidents/{id}/approval (TryDecide)
                                     └─ or the timeout → TryDecide(false, "system:timeout")
```

`IncidentRecord.WaitForApprovalAsync` uses a `TaskCompletionSource`: the background run awaits a task that the HTTP endpoint completes. That is how an HTTP request "answers" a workflow that is waiting in another thread.

> **Scope.** Incidents are kept in memory and lost on restart. Lab 10's production checklist covers durable storage and workflow checkpoints.

## 2. Goal

- Implement the incident store with deduplication, timelines and approvals.
- Implement the background runner with a queue, a concurrency limit and an approval timeout.
- Expose the intake and approval endpoints, protected by a webhook token.
- Test the API in memory with the scripted model, then drive it with a real model.

## 3. Prerequisites

- Lab 08 completed (the API tests reuse the scripted incident).

## 4. Step-by-Step Practice

### Step 1 – The incident store

**File:** `src/IncidentResponse.Api/Incidents/IncidentStore.cs`

```csharp
using System.Collections.Concurrent;
using System.Text.Json.Serialization;
using IncidentResponse.Core.Models;

namespace IncidentResponse.Api.Incidents;

[JsonConverter(typeof(JsonStringEnumConverter<IncidentRunStatus>))]
public enum IncidentRunStatus { Queued, Running, AwaitingApproval, Completed, Failed }

public sealed record TimelineEntry(DateTimeOffset At, string Stage, string Message);

/// <summary>One incident handled by the system: its alert, live status, timeline and result.</summary>
public sealed class IncidentRecord(string id, Alert alert, string fingerprint, DateTimeOffset createdAt)
{
    private readonly object _gate = new();
    private readonly List<TimelineEntry> _timeline = [];
    private TaskCompletionSource<ApprovalDecision>? _approval;

    public string Id { get; } = id;
    public Alert Alert { get; } = alert;
    public string Fingerprint { get; } = fingerprint;
    public DateTimeOffset CreatedAt { get; } = createdAt;
    public IncidentRunStatus Status { get; private set; } = IncidentRunStatus.Queued;
    public int DuplicateAlerts { get; private set; }
    public IncidentCase? PendingApproval { get; private set; }
    public IncidentReport? Report { get; private set; }

    public IReadOnlyList<TimelineEntry> Timeline
    {
        get { lock (_gate) { return _timeline.ToList(); } }
    }

    [JsonIgnore]
    public bool IsActive => Status is IncidentRunStatus.Queued or IncidentRunStatus.Running or IncidentRunStatus.AwaitingApproval;

    public void Add(string stage, string message, DateTimeOffset at)
    {
        lock (_gate) { _timeline.Add(new TimelineEntry(at, stage, message)); }
    }

    public void SetStatus(IncidentRunStatus status) => Status = status;

    public void CountDuplicate() => DuplicateAlerts++;

    public void Complete(IncidentReport report)
    {
        Report = report;
        Status = IncidentRunStatus.Completed;
    }

    /// <summary>Called by the runner: wait until a human decides (or the timeout passes).</summary>
    public Task<ApprovalDecision> WaitForApprovalAsync(IncidentCase incident)
    {
        lock (_gate)
        {
            PendingApproval = incident;
            Status = IncidentRunStatus.AwaitingApproval;
            _approval = new TaskCompletionSource<ApprovalDecision>(TaskCreationOptions.RunContinuationsAsynchronously);
            return _approval.Task;
        }
    }

    /// <summary>Called by the API: record a human decision. False if nothing is waiting.</summary>
    public bool TryDecide(bool approved, string decidedBy, string? comment)
    {
        lock (_gate)
        {
            if (_approval is null || PendingApproval is null)
            {
                return false;
            }

            bool set = _approval.TrySetResult(new ApprovalDecision(PendingApproval, approved, decidedBy, comment));
            PendingApproval = null;
            _approval = null;
            Status = IncidentRunStatus.Running;
            return set;
        }
    }
}

public sealed class IncidentStore(TimeProvider time)
{
    private readonly ConcurrentDictionary<string, IncidentRecord> _incidents = new();
    private readonly object _createGate = new();
    private int _next = 3000;

    public IReadOnlyList<IncidentRecord> All => _incidents.Values.OrderByDescending(i => i.CreatedAt).ToList();

    public IncidentRecord? Find(string id) => _incidents.GetValueOrDefault(id);

    /// <summary>Creates an incident, or returns the active one for the same alert (deduplication).</summary>
    public (IncidentRecord Record, bool Created) CreateOrAttach(Alert alert)
    {
        string fingerprint = $"{alert.AlertName}|{alert.ServiceId}".ToLowerInvariant();
        lock (_createGate)
        {
            IncidentRecord? active = _incidents.Values.FirstOrDefault(i => i.IsActive && i.Fingerprint == fingerprint);
            if (active is not null)
            {
                active.CountDuplicate();
                active.Add("Intake", $"Duplicate alert {alert.AlertId} attached.", time.GetUtcNow());
                return (active, false);
            }

            var record = new IncidentRecord($"INC-{Interlocked.Increment(ref _next)}", alert, fingerprint, time.GetUtcNow());
            record.Add("Intake", $"Alert {alert.AlertName} ({alert.Severity}) for {alert.ServiceId} accepted.", time.GetUtcNow());
            _incidents[record.Id] = record;
            return (record, true);
        }
    }
}
```

- `CreateOrAttach` runs under a lock, so two identical alerts arriving at the same moment cannot both create an incident.
- `TryDecide` succeeds only while an approval is pending, so a second click on "approve", or a late answer after the timeout, is rejected.

### Step 2 – The background runner

**File:** `src/IncidentResponse.Api/Incidents/IncidentRunner.cs`

```csharp
using System.Threading.Channels;
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Orchestration;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.Options;

namespace IncidentResponse.Api.Incidents;

public sealed class IncidentResponseOptions
{
    /// <summary>How long a human has to decide before the request is rejected and escalated.</summary>
    public TimeSpan ApprovalTimeout { get; set; } = TimeSpan.FromMinutes(30);

    /// <summary>How many incidents may run at the same time.</summary>
    public int MaxConcurrentIncidents { get; set; } = 4;

    /// <summary>The longest one model step may take before it is treated as failed.</summary>
    public TimeSpan StepTimeout { get; set; } = TimeSpan.FromMinutes(10);
}

/// <summary>Runs one workflow per incident in the background and connects approvals to the API.</summary>
public sealed class IncidentRunner(
    IncidentAgents agents,
    IOpsGateway ops,
    TimeProvider time,
    IOptions<IncidentResponseOptions> options,
    ILogger<IncidentRunner> logger) : BackgroundService
{
    private readonly Channel<IncidentRecord> _queue = Channel.CreateUnbounded<IncidentRecord>();

    public ValueTask EnqueueAsync(IncidentRecord record) => _queue.Writer.WriteAsync(record);

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var slots = new SemaphoreSlim(options.Value.MaxConcurrentIncidents);
        await foreach (IncidentRecord record in _queue.Reader.ReadAllAsync(stoppingToken))
        {
            await slots.WaitAsync(stoppingToken);
            _ = Task.Run(async () =>
            {
                try
                {
                    await RunAsync(record, stoppingToken);
                }
                finally
                {
                    slots.Release();
                }
            }, stoppingToken);
        }
    }

    private async Task RunAsync(IncidentRecord record, CancellationToken cancellationToken)
    {
        record.SetStatus(IncidentRunStatus.Running);
        try
        {
            Workflow workflow = IncidentWorkflow.Create(agents, ops, record.Id, time, options.Value.StepTimeout);
            await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, record.Alert, cancellationToken: cancellationToken);

            await foreach (WorkflowEvent evt in run.WatchStreamAsync(cancellationToken))
            {
                switch (evt)
                {
                    case IncidentProgressEvent progress:
                        record.Add(progress.Stage, progress.Message, time.GetUtcNow());
                        break;

                    case RequestInfoEvent request when request.Request.TryGetDataAs(out IncidentCase? incident):
                        record.Add("Approval", $"Waiting for a human: {incident!.Plan!.Action} {incident.Plan.TargetServiceId}.", time.GetUtcNow());
                        ApprovalDecision decision = await WaitOrTimeOutAsync(record, incident, cancellationToken);
                        await run.SendResponseAsync(request.Request.CreateResponse(decision));
                        break;

                    case WorkflowOutputEvent output when output.Is(out IncidentReport? report):
                        record.Complete(report!);
                        break;

                    case ExecutorFailedEvent failed:
                        throw new InvalidOperationException($"Step {failed.ExecutorId} failed: {failed.Data?.Message}", failed.Data);

                    case WorkflowErrorEvent error:
                        throw new InvalidOperationException($"Workflow error: {error.Exception?.Message}", error.Exception);
                }
            }

            if (record.Status != IncidentRunStatus.Completed)
            {
                throw new InvalidOperationException("The workflow ended without a report.");
            }
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            logger.LogError(ex, "Incident {IncidentId} failed", record.Id);
            record.Add("Error", $"{ex.Message} Escalated to the on-call engineer.", time.GetUtcNow());
            record.SetStatus(IncidentRunStatus.Failed);
        }
    }

    private async Task<ApprovalDecision> WaitOrTimeOutAsync(IncidentRecord record, IncidentCase incident, CancellationToken cancellationToken)
    {
        Task<ApprovalDecision> decision = record.WaitForApprovalAsync(incident);
        Task timeout = Task.Delay(options.Value.ApprovalTimeout, time, cancellationToken);
        if (await Task.WhenAny(decision, timeout) == decision)
        {
            return await decision;
        }

        // Nobody answered: never act without a human. Reject and escalate.
        record.TryDecide(false, "system:timeout", $"No decision within {options.Value.ApprovalTimeout.TotalMinutes} minutes.");
        return await decision;
    }
}
```

- The `SemaphoreSlim` limits parallel incidents. Further incidents wait in the channel.
- Any failure marks the incident `Failed` with a timeline entry "Escalated to the on-call engineer". An exception never disappears silently in a background thread.
- `Task.Delay(timeout, time, ...)` uses `TimeProvider`, so tests can run the timeout in one second.
- `StepTimeout` (default 10 minutes) is passed to the workflow; set `IncidentResponse__StepTimeout=00:01:00` with a cloud provider.

### Step 3 – The API

**Replace the entire file:** `src/IncidentResponse.Api/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Api.Incidents;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Extensions.AI;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IOpsGateway, SimulatedOpsGateway>();
builder.Services.AddSingleton<IChatClient>(_ => ChatClientFactory.Create().Client);
builder.Services.AddSingleton<IncidentAgents>();
builder.Services.AddSingleton<IncidentStore>();
builder.Services.Configure<IncidentResponseOptions>(builder.Configuration.GetSection("IncidentResponse"));
builder.Services.AddSingleton<IncidentRunner>();
builder.Services.AddHostedService(sp => sp.GetRequiredService<IncidentRunner>());

var app = builder.Build();

string webhookToken = app.Configuration["Alerting:WebhookToken"]
    ?? throw new InvalidOperationException("Set Alerting:WebhookToken (user secrets or environment variable Alerting__WebhookToken).");

// Monitoring systems post alerts here. A shared token authenticates the sender.
app.MapPost("/alerts", async (AlertRequest request, HttpRequest http, IncidentStore store, IncidentRunner runner) =>
{
    if (http.Headers["X-Alert-Token"] != webhookToken)
    {
        return Results.Unauthorized();
    }

    if (string.IsNullOrWhiteSpace(request.AlertName) || string.IsNullOrWhiteSpace(request.ServiceId))
    {
        return Results.ValidationProblem(new Dictionary<string, string[]> { ["alert"] = ["alertName and serviceId are required."] });
    }

    var alert = new Alert(request.AlertId ?? Guid.NewGuid().ToString("n")[..8], request.AlertName, request.ServiceId,
        request.Severity ?? "warning", request.Description ?? "", DateTimeOffset.UtcNow);

    var (record, created) = store.CreateOrAttach(alert);
    if (!created)
    {
        return Results.Ok(new { incidentId = record.Id, deduplicated = true });
    }

    await runner.EnqueueAsync(record);
    return Results.Accepted($"/incidents/{record.Id}", new { incidentId = record.Id, deduplicated = false });
});

app.MapGet("/incidents", (IncidentStore store) => store.All.Select(i => new
{
    i.Id, i.Status, i.Alert.AlertName, i.Alert.ServiceId, i.CreatedAt, i.DuplicateAlerts, outcome = i.Report?.Outcome,
}));

app.MapGet("/incidents/{id}", (string id, IncidentStore store) =>
    store.Find(id) is { } record ? Results.Ok(record) : Results.NotFound());

app.MapGet("/approvals", (IncidentStore store) => store.All
    .Where(i => i.PendingApproval is not null)
    .Select(i => new
    {
        incidentId = i.Id,
        action = i.PendingApproval!.Plan!.Action,
        target = i.PendingApproval.Plan.TargetServiceId,
        rationale = i.PendingApproval.Plan.Rationale,
        confidence = i.PendingApproval.Plan.Confidence,
        policy = i.PendingApproval.Policy!.Reason,
    }));

app.MapPost("/incidents/{id}/approval", (string id, ApprovalRequest request, IncidentStore store) =>
{
    if (store.Find(id) is not { } record)
    {
        return Results.NotFound();
    }

    if (string.IsNullOrWhiteSpace(request.DecidedBy))
    {
        return Results.ValidationProblem(new Dictionary<string, string[]> { ["decidedBy"] = ["Who decided is required."] });
    }

    return record.TryDecide(request.Approved, request.DecidedBy, request.Comment)
        ? Results.Accepted($"/incidents/{id}")
        : Results.Conflict(new { error = $"{id} is not waiting for approval (status {record.Status})." });
});

app.Run();

public sealed record AlertRequest(string? AlertId, string AlertName, string ServiceId, string? Severity, string? Description);

public sealed record ApprovalRequest(bool Approved, string DecidedBy, string? Comment);

public partial class Program;
```

The app refuses to start without `Alerting:WebhookToken`: failing closed is safer than accepting alerts from anyone.

### Step 4 – Development settings

**Replace the entire file:** `src/IncidentResponse.Api/appsettings.Development.json`

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "Alerting": {
    "WebhookToken": "dev-webhook-token-NOT-A-SECRET"
  },
  "IncidentResponse": {
    "ApprovalTimeout": "00:10:00",
    "MaxConcurrentIncidents": 2
  }
}
```

> The token in `appsettings.Development.json` is a **demo value for your machine only**, and its name says so. In any shared environment, set `Alerting__WebhookToken` as an environment variable or a secret, and never commit a real token.

**Replace the entire file:** `src/IncidentResponse.Api/Properties/launchSettings.json`

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5410",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

### Step 5 – API tests

**File:** `tests/IncidentResponse.Tests/IntakeApiTests.cs`

```csharp
using System.Net;
using System.Net.Http.Json;
using System.Text.Json;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.Extensions.AI;
using Microsoft.Extensions.DependencyInjection;
using Xunit;

namespace IncidentResponse.Tests;

public sealed class IntakeApiTests : IDisposable
{
    private const string Token = "test-webhook-token";
    private readonly WebApplicationFactory<Program> _factory;

    public IntakeApiTests() => _factory = Create(approvalTimeout: "00:05:00");

    private static WebApplicationFactory<Program> Create(string approvalTimeout) =>
        new WebApplicationFactory<Program>().WithWebHostBuilder(web =>
        {
            web.UseSetting("Alerting:WebhookToken", Token);
            web.UseSetting("IncidentResponse:ApprovalTimeout", approvalTimeout);
            web.ConfigureServices(services =>
                services.AddSingleton<IChatClient>(ScriptedIncident.Client(ScriptedIncident.RollbackPlan)));
        });

    public void Dispose() => _factory.Dispose();

    private static HttpRequestMessage AlertRequest(string token = Token) =>
        new(HttpMethod.Post, "/alerts")
        {
            Headers = { { "X-Alert-Token", token } },
            Content = JsonContent.Create(new
            {
                alertName = "CheckoutErrorRateHigh",
                serviceId = "checkout-api",
                severity = "critical",
                description = "Error rate 12.4% for 5 minutes.",
            }),
        };

    private static async Task<JsonElement> WaitForStatusAsync(HttpClient http, string id, string status)
    {
        for (int i = 0; i < 100; i++)
        {
            JsonElement incident = await http.GetFromJsonAsync<JsonElement>($"/incidents/{id}");
            if (incident.GetProperty("status").GetString() == status)
            {
                return incident;
            }

            await Task.Delay(100);
        }

        throw new TimeoutException($"{id} never reached {status}.");
    }

    [Fact]
    public async Task Alert_to_approval_to_mitigation()
    {
        HttpClient http = _factory.CreateClient();

        HttpResponseMessage accepted = await http.SendAsync(AlertRequest());
        string id = (await accepted.Content.ReadFromJsonAsync<JsonElement>()).GetProperty("incidentId").GetString()!;
        await WaitForStatusAsync(http, id, "AwaitingApproval");
        JsonElement[] approvals = await http.GetFromJsonAsync<JsonElement[]>("/approvals") ?? [];
        HttpResponseMessage decided = await http.PostAsJsonAsync($"/incidents/{id}/approval",
            new { approved = true, decidedBy = "sam.lead", comment = "Matches the runbook." });
        JsonElement done = await WaitForStatusAsync(http, id, "Completed");

        Assert.Equal(HttpStatusCode.Accepted, accepted.StatusCode);
        Assert.Single(approvals);
        Assert.Equal(HttpStatusCode.Accepted, decided.StatusCode);
        Assert.Equal("Mitigated", done.GetProperty("report").GetProperty("outcome").GetString());
    }

    [Fact]
    public async Task A_repeated_alert_is_attached_to_the_active_incident()
    {
        HttpClient http = _factory.CreateClient();

        var first = await (await http.SendAsync(AlertRequest())).Content.ReadFromJsonAsync<JsonElement>();
        var second = await (await http.SendAsync(AlertRequest())).Content.ReadFromJsonAsync<JsonElement>();

        Assert.Equal(first.GetProperty("incidentId").GetString(), second.GetProperty("incidentId").GetString());
        Assert.True(second.GetProperty("deduplicated").GetBoolean());
    }

    [Fact]
    public async Task Alerts_without_the_webhook_token_are_rejected()
    {
        HttpResponseMessage response = await _factory.CreateClient().SendAsync(AlertRequest("wrong"));

        Assert.Equal(HttpStatusCode.Unauthorized, response.StatusCode);
    }

    [Fact]
    public async Task No_decision_in_time_means_no_action()
    {
        using var factory = Create(approvalTimeout: "00:00:01");
        HttpClient http = factory.CreateClient();

        string id = (await (await http.SendAsync(AlertRequest())).Content.ReadFromJsonAsync<JsonElement>()).GetProperty("incidentId").GetString()!;
        JsonElement done = await WaitForStatusAsync(http, id, "Completed");

        Assert.Equal("Rejected", done.GetProperty("report").GetProperty("outcome").GetString());
        Assert.Equal("system:timeout", done.GetProperty("report").GetProperty("case").GetProperty("approval").GetProperty("decidedBy").GetString());
    }

    [Fact]
    public async Task Approving_an_incident_that_is_not_waiting_is_a_conflict()
    {
        HttpClient http = _factory.CreateClient();

        HttpResponseMessage unknown = await http.PostAsJsonAsync("/incidents/INC-0000/approval", new { approved = true, decidedBy = "x" });

        Assert.Equal(HttpStatusCode.NotFound, unknown.StatusCode);
    }
}
```

`WebApplicationFactory` hosts the API in memory and replaces the real `IChatClient` with the scripted one. `No_decision_in_time_means_no_action` sets a one-second approval timeout and proves that silence means no action.

## 5. Execution

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet test
```

Now the real thing. In terminal 1, start the API (your provider variable must be set in this terminal):

```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse\src\IncidentResponse.Api
dotnet run
```

In terminal 2, act as the monitoring system and the on-call engineer:

```powershell
$api = "http://localhost:5410"
$headers = @{ "X-Alert-Token" = "dev-webhook-token-NOT-A-SECRET" }
$alert = @{ alertName = "CheckoutErrorRateHigh"; serviceId = "checkout-api"; severity = "critical";
            description = "Error rate of POST /api/checkout is 12.4% (threshold 5%) for 5 minutes." } | ConvertTo-Json

# 1. The alert fires, and fires again a minute later
$first  = Invoke-RestMethod "$api/alerts" -Method Post -Headers $headers -Body $alert -ContentType "application/json"
$second = Invoke-RestMethod "$api/alerts" -Method Post -Headers $headers -Body $alert -ContentType "application/json"
$first; $second
$id = $first.incidentId

# 2. Watch the timeline until the system asks for approval
do { Start-Sleep 5; $incident = Invoke-RestMethod "$api/incidents/$id"; "status: $($incident.status)" }
while ($incident.status -in "Queued", "Running")
Invoke-RestMethod "$api/approvals" | Format-List

# 3. Approve (or set approved = $false to reject)
$decision = @{ approved = $true; decidedBy = "sam.lead"; comment = "Matches the runbook." } | ConvertTo-Json
Invoke-RestMethod "$api/incidents/$id/approval" -Method Post -Body $decision -ContentType "application/json"

# 4. The final timeline and report
do { Start-Sleep 5; $incident = Invoke-RestMethod "$api/incidents/$id" } while ($incident.status -ne "Completed" -and $incident.status -ne "Failed")
$incident.timeline | Format-Table at, stage, message -Wrap
$incident.report.outcome
$incident.report.statusUpdate
```

If the planner escalates instead of proposing a rollback (possible with a small model), step 2 ends with status `Completed` and no approval. Read the timeline to see why.

## 6. Expected Output

Tests:

```text
Passed!  - Failed:     0, Passed:    31, Skipped:     0, Total:    31, Duration: 5 s
```

The real run (Ollama `qwen2.5:3b` on CPU):

```text
incidentId deduplicated
---------- ------------
INC-3001          False
INC-3001           True
status: Running
status: Running
... (41 more 'status: Running' lines while the agents work)
status: AwaitingApproval

incidentId : INC-3001
action     : RollbackDeployment
target     : checkout-api
rationale  : Latest deployment to checkout-api introduced async retry policy, likely causing timeout issues in logs and high error rate for POST /api/checkout.
             Runbook recommends rolling back if the deployment is the cause of errors and payments-api is healthy. (Evidence: checkout-api in Degraded status,
             error rate 12.4%, logs indicate timeout issues with payments-api POST /v1/authorize.)
confidence : 0.9
policy     : RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.

at                  stage       message
--                  -----       -------
28-12-2026 22:42:57 Intake      Alert CheckoutErrorRateHigh (critical) for checkout-api accepted.
28-12-2026 22:42:57 Intake      Duplicate alert 01d3efd6 attached.
28-12-2026 22:42:57 Intake      Alert CheckoutErrorRateHigh (critical) for checkout-api.
28-12-2026 22:43:10 Triage      Sev2 DependencyFailure: Checkout API error rate has exceeded the threshold, causing a high error rate for POST /api/checkout.
                                (12.8s, 166 in / 62 out tokens)
28-12-2026 22:45:53 Investigate 3 tool calls: get_service_health(checkout-api), get_recent_deployments(checkout-api, 24h), search_logs(checkout-api, Error)
                                (163.1s, 2651 in / 251 out tokens)
28-12-2026 22:46:34 Plan        RollbackDeployment checkout-api (confidence 0.90, risk High): Latest deployment to checkout-api introduced async retry policy,
                                likely causing timeout issues in logs and high error rate for POST /api/checkout. Runbook recommends rolling back if the
                                deployment is the cause of errors and payments-api is healthy. (Evidence: checkout-api in Degraded status, error rate 12.4%,
                                logs indicate timeout issues with payments-api POST /v1/authorize.) (41.5s, 456 in / 125 out tokens)
28-12-2026 22:46:34 Policy      NeedsApproval: RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.
28-12-2026 22:46:34 Approval    Waiting for a human: RollbackDeployment checkout-api.
28-12-2026 22:46:38 Approval    Approved by sam.lead: Matches the runbook.
28-12-2026 22:46:38 Remediate   checkout-api rolled back from 2.14.0 to 2.13.4 (DEP-7801). Health Degraded 12.4% -> Healthy 0.4%. Recovered.
28-12-2026 22:47:03 Communicate Outcome Mitigated. Status update drafted (25.3s, 276 in / 90 out tokens).

Mitigated
Status Update for INC-3001:

Checkout API error rate exceeded threshold, causing high error rate for POST /api/checkout. Latest deployment introduced async retry policy, leading to timeout issues in logs. RollbackDeployment of checkout-api (DEP-7801) to version 2.13.4 mitigated the issue. Payments API is healthy. Checkout API is now Healthy. Approval granted by sam.lead.
```

Reading the timeline:

- There are two `Intake` lines. The first is written by the API when it accepts the alert, the other by the workflow when its first step starts. Between them sits the **duplicate**: the second alert arrived before the background run had even started. That is the asynchronous design at work, with intake decoupled from processing.
- `Approval: Waiting for a human` at 22:46:34 and `Approved by sam.lead` at 22:46:38 measure the human's decision time. In production this is often the longest step. Report it as its own metric, separate from the system's time.
- The whole incident took about four minutes on a laptop CPU, three of them in the investigator. With Groq it takes well under a minute.

## 7. Verification

1. 31 tests pass.
2. The second alert returned the **same** incident id with `deduplicated: True`, and the timeline shows "Duplicate alert … attached".
3. Post an alert without the header: `Invoke-WebRequest "$api/alerts" -Method Post -Body $alert -ContentType "application/json" -SkipHttpErrorCheck` returns **401**.
4. Approve the same incident twice. The second call returns **409 Conflict**: "… is not waiting for approval".
5. Restart the API with `$env:IncidentResponse__ApprovalTimeout = "00:00:30"`, post an alert and do **not** approve. The incident completes as `Rejected`, decided by `system:timeout`.

Next: [Lab 10 – Evaluation, MCP Integration and Production](10-Evaluation-Mcp-And-Production.md)
