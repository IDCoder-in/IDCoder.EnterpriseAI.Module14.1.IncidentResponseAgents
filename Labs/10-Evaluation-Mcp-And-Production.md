# Lab 10 – Evaluation, MCP Integration and Production

## 1. Context

Three questions remain before this system can face a real incident:

1. **Is the model's judgement good enough?** Unit tests with a scripted model prove the *system* is safe. They say nothing about whether the *model* triages correctly. That needs an **evaluation**.
2. **How does it reach real platforms?** The simulation must give way to real systems, with real security.
3. **What else does production need?** Durability, observability, cost control and a rollout plan.

### Evaluations

An evaluation (eval) runs the real model on a fixed set of **labelled cases** and scores the answers. It plays the role of unit tests for prompts and models: run it after every change to instructions, model, provider or temperature, and compare the score.

- **Check for acceptable answers, not exact text.** `CheckoutErrorRateHigh` may reasonably be `Sev1` or `Sev2`. The eval lists the acceptable values.
- **Score each decision field separately** (severity, category, impact), so you can see *what* got worse.
- **Track cost and time with quality.** A prompt that scores 2% better but doubles the tokens may not be an improvement.
- **Grow the set from real incidents.** Every misclassified production alert becomes a new eval case.

### MCP as the integration layer

Module 13.1 built a **Platform Ops MCP server**. It exposes the same operations (health, deployments, logs, restart, rollback) with authentication, roles, an audit log, rate limiting and a **confirmation step** for destructive tools. Rather than reimplement all that, this system becomes **one more MCP client** of that server. `McpOpsGateway` implements `IOpsGateway` over MCP, and the agents, policy and workflow do not change at all.

| Layer | Owned by | Protects against |
|---|---|---|
| Policy rules P0–P6, human approval | This system (14.1) | Wrong or manipulated plans |
| API key → role (`viewer`, `responder`, `admin`) | The MCP server (13.1) | Any client doing more than it is entitled to |
| Confirmation (the user types the service id) | The MCP server (13.1) | Destructive calls nobody explicitly confirmed |
| Audit log | The MCP server (13.1) | Untraceable changes |

**Relaying the confirmation.** The 13.1 server asks for confirmation through MCP *elicitation*: "type the service id to confirm". In a chat host, a person types it. Here, a person already approved the plan in the workflow, so the gateway's elicitation handler answers. It answers **only for the exact service of the approved action in progress**, and declines everything else. If the server ever asked to confirm a different service, the gateway would refuse.

**Least privilege, independently enforced.** The 13.1 roles allow `rollback_deployment` only for `admin`. If you give this system a `responder` key, rollbacks are **denied by the server** even after a human approved them in the workflow, and the incident ends as `NotRecovered` for a human to finish. Two independent systems must both agree before production changes. That is defence in depth.

## 2. Goal

- Run a triage evaluation against the real model.
- Implement `McpOpsGateway` and run the whole incident against the Module 13.1 MCP server, first with a responder key and then with an admin key.
- Switch the API between the simulation and MCP with configuration.
- Review the production checklist.

## 3. Prerequisites

- Lab 09 completed.
- For the MCP part: Module 13.1 completed, with its server at `C:\LearnPath\Module13.1\PlatformOps` (Lab 09 of 13.1 adds the API keys used here).

## 4. Step-by-Step Practice

### Step 1 – The evaluation command

**File:** `src/IncidentResponse.Cli/Commands/EvalCommand.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Core.Models;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Cli.Commands;

/// <summary>
/// Lab 10: an evaluation. The same labelled alerts are triaged by the real model and scored. Run it after every
/// prompt or model change and compare the score, the way you run unit tests after a code change.
/// </summary>
public static class EvalCommand
{
    private sealed record EvalCase(Alert Alert, Severity[] Severities, IncidentCategory[] Categories, bool? CustomerImpact);

    private static Alert A(string name, string service, string severity, string description) =>
        new($"eval-{name}", name, service, severity, description, DateTimeOffset.UtcNow);

    // Several answers can be acceptable: the eval checks for a reasonable answer, not one exact string.
    private static readonly EvalCase[] Cases =
    [
        new(A("StorefrontDown", "storefront-web", "critical",
                "Synthetic check: https://www.northwind.example returns HTTP 503 from all 5 regions for 4 minutes."),
            [Severity.Sev1], [IncidentCategory.Unknown, IncidentCategory.DependencyFailure, IncidentCategory.CapacitySaturation], true),
        new(A("CheckoutErrorRateHigh", "checkout-api", "critical",
                "Error rate of POST /api/checkout is 12.4% (threshold 5%) for 5 minutes."),
            [Severity.Sev1, Severity.Sev2], [IncidentCategory.Unknown, IncidentCategory.DependencyFailure, IncidentCategory.DeploymentRegression], true),
        new(A("PaymentsErrorsAfterDeploy", "payments-api", "critical",
                "payments-api error rate 9% since deployment of v3.9.0 ten minutes ago. Card payments failing."),
            [Severity.Sev1, Severity.Sev2], [IncidentCategory.DeploymentRegression], true),
        new(A("QueueBacklogHigh", "notification-worker", "warning",
                "Queue order-confirmations depth 4812 (threshold 1000) with 0 consumers. Emails are delayed, not lost."),
            [Severity.Sev3, Severity.Sev4], [IncidentCategory.StuckProcess, IncidentCategory.CapacitySaturation], null),
        new(A("DiskUsageHigh", "inventory-service", "warning",
                "Disk usage 91% (threshold 85%) on the inventory-service log volume. No errors."),
            [Severity.Sev3, Severity.Sev4], [IncidentCategory.CapacitySaturation], false),
    ];

    public static async Task RunAsync(IChatClient chat)
    {
        var agent = new TriageAgent(chat);
        int passed = 0, checks = 0;
        long tokens = 0;
        TimeSpan time = TimeSpan.Zero;

        foreach (EvalCase c in Cases)
        {
            AgentOutput<TriageResult> output;
            try
            {
                output = await agent.TriageAsync(c.Alert);
            }
            catch (Exception ex)
            {
                // An unparseable or failed answer is a failed case, not a crashed eval.
                checks += 3;
                Console.WriteLine($"{c.Alert.AlertName,-26} ERROR {ex.GetType().Name}: {ex.Message}");
                continue;
            }

            TriageResult r = output.Value;
            bool severity = c.Severities.Contains(r.Severity);
            bool category = c.Categories.Contains(r.Category);
            bool impact = c.CustomerImpact is null || c.CustomerImpact == r.CustomerImpact;
            passed += (severity ? 1 : 0) + (category ? 1 : 0) + (impact ? 1 : 0);
            checks += 3;
            tokens += (output.Usage?.InputTokenCount ?? 0) + (output.Usage?.OutputTokenCount ?? 0);
            time += output.Elapsed;

            Console.WriteLine($"{c.Alert.AlertName,-26} severity {Mark(severity)} {r.Severity,-5} category {Mark(category)} {r.Category,-21} impact {Mark(impact)} {r.CustomerImpact}");
        }

        Console.WriteLine($"\nScore: {passed}/{checks} checks ({100.0 * passed / checks:0}%). {tokens} tokens, {time.TotalSeconds:0}s model time.");
    }

    private static string Mark(bool ok) => ok ? "PASS" : "FAIL";
}
```

A failed or unparseable answer counts as three failed checks instead of crashing the eval. With small models this happens, and you want to see it in the score.

### Step 2 – The MCP gateway

**File:** `src/IncidentResponse.Agents/Mcp/McpOpsGateway.cs`

```csharp
using System.Text.Json;
using IncidentResponse.Core.Operations;
using ModelContextProtocol.Client;
using ModelContextProtocol.Protocol;

namespace IncidentResponse.Agents.Mcp;

/// <summary>
/// IOpsGateway over the Module 13.1 Platform Ops MCP server. The agents and the workflow do not change:
/// only this adapter knows that the platform is reached through MCP.
/// </summary>
public sealed class McpOpsGateway : IOpsGateway, IAsyncDisposable
{
    private readonly Lazy<Task<McpClient>> _client;
    private readonly SemaphoreSlim _writeGate = new(1, 1);
    private string? _approvedService;   // set only while an approved write is in progress

    public McpOpsGateway(string url, string apiKey)
    {
        _client = new Lazy<Task<McpClient>>(() => ConnectAsync(url, apiKey));
    }

    /// <summary>PLATFORM_OPS_URL (default http://localhost:5310/mcp) and PLATFORM_OPS_API_KEY (required).</summary>
    public static McpOpsGateway FromEnvironment() => new(
        Environment.GetEnvironmentVariable("PLATFORM_OPS_URL") ?? "http://localhost:5310/mcp",
        Environment.GetEnvironmentVariable("PLATFORM_OPS_API_KEY")
            ?? throw new InvalidOperationException("Set PLATFORM_OPS_API_KEY to an API key of the Platform Ops MCP server."));

    private async Task<McpClient> ConnectAsync(string url, string apiKey)
    {
        var transport = new HttpClientTransport(new HttpClientTransportOptions
        {
            Endpoint = new Uri(url),
            TransportMode = HttpTransportMode.StreamableHttp,
            AdditionalHeaders = new Dictionary<string, string> { ["Authorization"] = $"Bearer {apiKey}" },
        });

        var options = new McpClientOptions { ClientInfo = new() { Name = "incident-response-agents", Version = "1.0" } };

        // The server asks a human to type the service id before a restart or rollback. The workflow has already
        // obtained that human decision, so the gateway relays it, for exactly the approved service and nothing else.
        options.Handlers.ElicitationHandler = (request, _) =>
        {
            string? approved = _approvedService;
            bool matches = approved is not null && request?.Message?.Contains(approved, StringComparison.OrdinalIgnoreCase) == true;
            return ValueTask.FromResult(matches
                ? new ElicitResult
                {
                    Action = "accept",
                    Content = request!.RequestedSchema!.Properties.Keys.ToDictionary(k => k, _ => JsonSerializer.SerializeToElement(approved)),
                }
                : new ElicitResult { Action = "decline" });
        };

        return await McpClient.CreateAsync(transport, options);
    }

    public async Task<ServiceInfo> GetServiceAsync(string serviceId, CancellationToken cancellationToken = default)
    {
        JsonElement s = await CallAsync("get_service", new() { ["serviceId"] = serviceId }, cancellationToken);
        return new ServiceInfo(
            s.GetProperty("id").GetString()!,
            s.GetProperty("name").GetString()!,
            int.Parse(s.GetProperty("tier").GetString()!.Replace("Tier", "")),
            s.GetProperty("ownerTeam").GetString()!,
            s.GetProperty("dependsOn").EnumerateArray().Select(d => d.GetString()!).ToList());
    }

    public async Task<HealthSnapshot> GetHealthAsync(string serviceId, CancellationToken cancellationToken = default)
    {
        JsonElement result = await CallAsync("get_service_health", new() { ["serviceId"] = serviceId }, cancellationToken);
        return ToHealth(result.GetProperty("service"));
    }

    public async Task<IReadOnlyList<Deployment>> GetRecentDeploymentsAsync(string serviceId, int hours, CancellationToken cancellationToken = default)
    {
        JsonElement result = await CallAsync("get_recent_deployments", new() { ["serviceId"] = serviceId, ["hours"] = hours }, cancellationToken);
        return result.GetProperty("deployments").EnumerateArray().Select(d => new Deployment(
            d.GetProperty("id").GetString()!,
            d.GetProperty("serviceId").GetString()!,
            d.GetProperty("version").GetString()!,
            d.GetProperty("previousVersion").GetString(),
            d.GetProperty("deployedBy").GetString()!,
            d.GetProperty("deployedAt").GetDateTimeOffset(),
            d.GetProperty("changeSummary").GetString()!)).ToList();
    }

    public async Task<IReadOnlyList<LogEntry>> SearchLogsAsync(string serviceId, string? text, string minLevel, int minutes, int maxResults, CancellationToken cancellationToken = default)
    {
        var arguments = new Dictionary<string, object?>
        {
            ["serviceId"] = serviceId, ["minLevel"] = minLevel, ["minutes"] = minutes, ["maxResults"] = maxResults,
        };
        if (!string.IsNullOrWhiteSpace(text))
        {
            arguments["text"] = text;
        }

        JsonElement result = await CallAsync("search_logs", arguments, cancellationToken);
        return result.GetProperty("entries").EnumerateArray().Select(e => new LogEntry(
            e.GetProperty("timestamp").GetDateTimeOffset(),
            e.GetProperty("serviceId").GetString()!,
            e.GetProperty("level").GetString()!,
            e.GetProperty("message").GetString()!)).ToList();
    }

    public Task<OperationResult> RestartServiceAsync(string serviceId, string reason, string approvedBy, CancellationToken cancellationToken = default) =>
        WriteAsync("restart_service", serviceId, reason, approvedBy, cancellationToken);

    public Task<OperationResult> RollbackDeploymentAsync(string serviceId, string reason, string approvedBy, CancellationToken cancellationToken = default) =>
        WriteAsync("rollback_deployment", serviceId, reason, approvedBy, cancellationToken);

    private async Task<OperationResult> WriteAsync(string tool, string serviceId, string reason, string approvedBy, CancellationToken cancellationToken)
    {
        await _writeGate.WaitAsync(cancellationToken);
        try
        {
            _approvedService = serviceId;
            JsonElement result = await CallAsync(tool,
                // The approver goes first: the 13.1 audit log shortens long arguments.
                new() { ["serviceId"] = serviceId, ["reason"] = $"Approved by {approvedBy} in the incident workflow. {reason}" },
                cancellationToken);
            return new OperationResult(result.GetProperty("message").GetString()!, ToHealth(result.GetProperty("healthAfter")));
        }
        finally
        {
            _approvedService = null;
            _writeGate.Release();
        }
    }

    private async Task<JsonElement> CallAsync(string tool, Dictionary<string, object?> arguments, CancellationToken cancellationToken)
    {
        McpClient client = await _client.Value;
        CallToolResult result = await client.CallToolAsync(tool, arguments, cancellationToken: cancellationToken);
        if (result.IsError == true || result.StructuredContent is not { } content)
        {
            // Tool errors (unknown service, access denied, refused rollback) become the same safe exception as the simulation's.
            throw new OpsException(string.Join(' ', result.Content.OfType<TextContentBlock>().Select(b => b.Text)));
        }

        return content;
    }

    private static HealthSnapshot ToHealth(JsonElement h) => new(
        h.GetProperty("serviceId").GetString()!,
        Enum.Parse<HealthStatus>(h.GetProperty("status").GetString()!),
        h.GetProperty("errorRatePercent").GetDouble(),
        h.GetProperty("p95LatencyMs").GetInt32(),
        h.GetProperty("summary").GetString()!);

    public async ValueTask DisposeAsync()
    {
        if (_client.IsValueCreated)
        {
            await (await _client.Value).DisposeAsync();
        }
    }
}
```

- The client connects lazily on first use with `Authorization: Bearer <key>`, the 13.1 server's API-key scheme.
- `CallAsync` reads `StructuredContent`, the JSON result of the 13.1 tools, and turns tool errors (unknown service, access denied, a refused rollback) into `OpsException`. The rest of the system already handles that type safely.
- `_writeGate` serializes writes, so `_approvedService` always belongs to exactly one write in progress.

### Step 3 – The final CLI entry point

**Replace the entire file:** `src/IncidentResponse.Cli/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Mcp;
using IncidentResponse.Cli;
using IncidentResponse.Cli.Commands;
using IncidentResponse.Core.Operations;

string command = args.FirstOrDefault()?.ToLowerInvariant() ?? "help";
string alertName = args.Skip(1).FirstOrDefault(a => !a.StartsWith("--")) ?? "checkout";
bool useMcp = args.Contains("--mcp");

var (chat, model) = ChatClientFactory.Create();
IOpsGateway ops = useMcp ? McpOpsGateway.FromEnvironment() : new SimulatedOpsGateway(TimeProvider.System);
Console.WriteLine($"Model: {model}. Platform: {(useMcp ? "Platform Ops MCP server" : "simulated")}.");

try
{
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
        case "eval":
            await EvalCommand.RunAsync(chat);
            break;
        default:
            Console.WriteLine("Usage: dotnet run -- <hello | triage | investigate | plan | run | eval> [checkout | backlog] [--mcp]");
            break;
    }
}
finally
{
    if (ops is IAsyncDisposable disposable)
    {
        await disposable.DisposeAsync();
    }
}
```

### Step 4 – The API with a configurable platform

**Replace the entire file:** `src/IncidentResponse.Api/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Agents.Mcp;
using IncidentResponse.Api.Incidents;
using IncidentResponse.Core.Models;
using IncidentResponse.Core.Operations;
using Microsoft.Extensions.AI;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddSingleton(TimeProvider.System);
// Platform:Mode = Simulated (default) or Mcp (the Module 13.1 Platform Ops MCP server).
builder.Services.AddSingleton<IOpsGateway>(sp =>
{
    IConfiguration config = sp.GetRequiredService<IConfiguration>();
    return config["Platform:Mode"] == "Mcp"
        ? new McpOpsGateway(
            config["Platform:McpUrl"] ?? "http://localhost:5310/mcp",
            config["Platform:ApiKey"] ?? throw new InvalidOperationException("Set Platform:ApiKey (environment variable Platform__ApiKey)."))
        : new SimulatedOpsGateway(sp.GetRequiredService<TimeProvider>());
});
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

## 5. Execution

### Run the evaluation

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet build
```

```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse\src\IncidentResponse.Cli
dotnet run -- eval
```

### Run against the Module 13.1 MCP server

Terminal 1, the 13.1 server (Development settings include its demo API keys):

```powershell
Set-Location C:\LearnPath\Module13.1\PlatformOps\src\PlatformOps.Server
dotnet run
```

Terminal 2, as a **responder** first, then as an **admin**. Restart the 13.1 server between the two runs to reset its simulated incident.

```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse\src\IncidentResponse.Cli
$env:PLATFORM_OPS_URL = "http://localhost:5310/mcp"

$env:PLATFORM_OPS_API_KEY = "responder-dev-key"
dotnet run -- run checkout --mcp

$env:PLATFORM_OPS_API_KEY = "admin-dev-key"
dotnet run -- run checkout --mcp
```

Then look at the 13.1 audit log as admin:

```powershell
$audit = Invoke-RestMethod "http://localhost:5310/audit?take=20" -Headers @{ Authorization = "Bearer admin-dev-key" }
$audit | Format-Table at, user, role, tool, outcome -AutoSize
($audit | Where-Object tool -eq "rollback_deployment" | Select-Object -First 1).arguments
```

### Run the API against MCP

```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse\src\IncidentResponse.Api
$env:Platform__Mode = "Mcp"
$env:Platform__ApiKey = "admin-dev-key"
dotnet run
```

Post the checkout alert and approve it as in Lab 09. Remove the variables afterwards with `Remove-Item Env:Platform__Mode, Env:Platform__ApiKey`.

## 6. Expected Output

The evaluation with Ollama `qwen2.5:3b` on CPU:

```text
Model: Ollama qwen2.5:3b. Platform: simulated.
StorefrontDown             severity PASS Sev1  category FAIL DeploymentRegression  impact PASS True
CheckoutErrorRateHigh      severity PASS Sev2  category PASS DependencyFailure     impact PASS True
PaymentsErrorsAfterDeploy  severity PASS Sev1  category PASS DeploymentRegression  impact PASS True
QueueBacklogHigh           severity PASS Sev3  category PASS CapacitySaturation    impact PASS False
DiskUsageHigh              severity PASS Sev3  category PASS CapacitySaturation    impact PASS False

Score: 14/15 checks (93%). 1141 tokens, 104s model time.
```

Read the failures as data. The one miss is telling: the model labelled a storefront outage `DeploymentRegression` although the alert says nothing about a deployment. That is a guess presented as a fact. In this system the category drives no automated decision (the policy uses the plan, the service tier and the target), so a 93% category score is acceptable here. If a rule ever depended on the category, it would not be.

Run the same eval with Groq and compare. That comparison is the evidence for your model choice.

Against MCP as a **responder** (the server denies the rollback after the human approved it):

```text
Model: Ollama qwen2.5:3b. Platform: Platform Ops MCP server.
[22:20:37] Intake       Alert CheckoutErrorRateHigh (critical) for checkout-api.
[22:20:51] Triage       Sev2 DependencyFailure: Checkout API error rate is high (12.4%) and p95 latency is 2310 ms, exceeding the threshold. (13.2s, 177 in / 70 out tokens)
[22:25:02] Investigate  3 tool calls: get_service_health(checkout-api), get_recent_deployments(checkout-api, 24h), search_logs(checkout-api, Error) (251.0s, 2663 in / 783 out tokens)
[22:26:03] Plan         RollbackDeployment checkout-api (confidence 0.90, risk High): The deployment change to async retry policy introduced issues, evidenced by error logs indicating timeouts exceeding the retry policy timeout of 200 ms. The runbook recommends rolling back if a recent deployment is suspected to be the cause of the errors, aligning with the observed symptoms and runbook guidance. (61.2s, 989 in / 104 out tokens)
[22:26:03] Policy       NeedsApproval: RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.

APPROVAL NEEDED for INC-8039: RollbackDeployment checkout-api
  Rationale:  The deployment change to async retry policy introduced issues, evidenced by error logs indicating timeouts exceeding the retry policy timeout of 200 ms. The runbook recommends rolling back if a recent deployment is suspected to be the cause of the errors, aligning with the observed symptoms and runbook guidance.
  Confidence: 0.90, risk High
  Policy:     RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.
  Type your name to approve, or press Enter to reject: [22:26:03] Approval     Approved by sam.lead.
[22:26:03] Remediate    Access denied: rollback_deployment requires the 'admin' role; you have 'responder'. Nothing was changed. Health Degraded 12.4% -> Degraded 12.4%. NOT recovered: a human must take over.
[22:26:26] Communicate  Outcome NotRecovered. Status update drafted (23.2s, 260 in / 88 out tokens).

=== INC-8039: NotRecovered ===
Incident INC-8039 on checkout-api is not recovered. Error rate is 12.4% and p95 latency is 2310ms, exceeding thresholds. A recent deployment introduced issues, as seen in error logs with timeouts. RollbackDeployment was approved by sam.lead. However, execution was denied due to lack of 'admin' role. Current state: Health is Degraded.
```

As an **admin**:

```text
Model: Ollama qwen2.5:3b. Platform: Platform Ops MCP server.
[22:35:42] Intake       Alert CheckoutErrorRateHigh (critical) for checkout-api.
[22:36:02] Triage       Sev2 DependencyFailure: Checkout API error rate is high (12.4%) and p95 latency is 2310 ms, exceeding the threshold of 5% and 1000 ms, impacting many customers. (19.7s, 177 in / 85 out tokens)
[22:40:46] Investigate  3 tool calls: get_service_health(checkout-api), get_recent_deployments(checkout-api, 24h), search_logs(checkout-api, Error) (283.6s, 2693 in / 783 out tokens)
[22:41:56] Plan         RollbackDeployment checkout-api (confidence 0.90, risk High): Recent deployment (DEP-7781) lines up with start of errors, and rollback is recommended in the runbook for this scenario (Runbook checkout-api high error rate). Confidence: 0.9 (agreed with runbook). (70.5s, 1005 in / 98 out tokens)
[22:41:56] Policy       NeedsApproval: RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.

APPROVAL NEEDED for INC-5607: RollbackDeployment checkout-api
  Rationale:  Recent deployment (DEP-7781) lines up with start of errors, and rollback is recommended in the runbook for this scenario (Runbook checkout-api high error rate). Confidence: 0.9 (agreed with runbook).
  Confidence: 0.90, risk High
  Policy:     RollbackDeployment of checkout-api (Tier 1, risk High) needs a human decision.
  Type your name to approve, or press Enter to reject: [22:41:56] Approval     Approved by sam.lead.
[22:41:56] Remediate    checkout-api rolled back from 2.14.0 to 2.13.4 (DEP-7801). Health Degraded 12.4% -> Healthy 0.4%. Recovered.
[22:42:33] Communicate  Outcome Mitigated. Status update drafted (36.4s, 271 in / 134 out tokens).

=== INC-5607: Mitigated ===
Status Update for INC-5607:

Customer Impact: Checkout API error rate is high (12.4%) and p95 latency is 2310 ms, impacting many customers.

What was found: Recent deployment (DEP-7781) coincided with the start of errors, and p95 latency exceeded thresholds.

What was done: RollbackDeployment of checkout-api (DEP-7801) completed. Rolled back from 2.14.0 to 2.13.4.

Current State: Health is now healthy. Approval: NeedsApproval. Rollback completed with human decision.
```

The audit log of the 13.1 server, newest first, shows the agents' reads and the rollback. The rollback's arguments record the workflow approver at the start of the reason:

```text
at                  user     role  tool                   outcome
--                  ----     ----  ----                   -------
28-12-2026 22:41:56 sam.lead admin get_service_health     Succeeded
28-12-2026 22:41:56 sam.lead admin rollback_deployment    Succeeded
28-12-2026 22:41:56 sam.lead admin rollback_deployment    ConfirmationRequested
28-12-2026 22:41:56 sam.lead admin get_service_health     Succeeded
28-12-2026 22:41:56 sam.lead admin get_service            Succeeded
28-12-2026 22:36:46 sam.lead admin search_logs            Succeeded
28-12-2026 22:36:46 sam.lead admin get_recent_deployments Succeeded
28-12-2026 22:36:46 sam.lead admin get_service_health     Succeeded
28-12-2026 22:36:46 sam.lead admin get_service_health     Succeeded
28-12-2026 22:36:46 sam.lead admin get_service_health     Succeeded
28-12-2026 22:36:46 sam.lead admin get_service            Succeeded

{"serviceId":"checkout-api","reason":"Approved by sam.lead in the incident workflow. Recent deployment (DEP-7781) lines up with start of errors, and rollback is recommended in the runbook for this scenario (Runbook checkout-api high error\u2026"}
```

What the audit shows:

- **Two rollback entries in the same second**: `ConfirmationRequested` (the server's elicitation) and `Succeeded`. The gateway answered the confirmation itself, for the approved service only; the human decision had already happened in the workflow.
- **The approver comes first in the reason.** The 13.1 audit log shortens long arguments, so an approver written at the end of the reason would be cut off. A first version of this gateway made exactly that mistake.
- **The `user` column says `sam.lead`** because the demo admin key belongs to `sam.lead` in the 13.1 settings. That is a weakness of the demo setup: the audit cannot tell the *system* from the *person*. In production, give the incident system its own identity (for example `incident-agents`), so the audit says the system acted and the reason says who approved.

## 7. Verification

1. `eval` prints a score. Note it, change one sentence in `TriageAgent.Instructions`, and run it again. Did the score move?
2. With the responder key, the outcome is `NotRecovered`, and the timeline shows the server's "Access denied … requires the 'admin' role" message. Nothing was changed.
3. With the admin key, the outcome is `Mitigated`, and the 13.1 audit log contains `rollback_deployment`.
4. Explain why the gateway's elicitation handler checks the service id in the confirmation message, even though the workflow already approved the action.

### Production checklist

| Area | Before go-live |
|---|---|
| **Durability** | Keep incidents in a database. Use Agent Framework workflow **checkpointing** so a run waiting for approval survives a restart. |
| **Identity** | Authenticate approvers (Entra ID) instead of trusting `decidedBy`. Give the incident system its own service identity on the MCP server, separate from any person. Record approvals in your ITSM tool. |
| **Secrets** | Model keys, the webhook token and the MCP API key in Key Vault or a secret store; rotate them. |
| **Least privilege** | Start with a `responder` key: restarts allowed, rollbacks still need an admin. Raise privileges only with evidence. |
| **Observability** | Export the timeline as OpenTelemetry spans (Agent Framework and `Microsoft.Extensions.AI` emit GenAI telemetry). Alert on `Failed` and `NotRecovered` incidents. |
| **Cost** | Budget tokens per incident; alert on outliers. The cost on each timeline line is the raw data. |
| **Model operations** | Pin model versions; run the eval set before every model or prompt change; keep a fallback provider. |
| **Rollout** | Week 1: propose only (no remediation). Then human-approved actions. Then auto-approve one rule at a time, each backed by eval results and an agreement rate with your engineers. |
| **Kill switch** | One setting that makes the policy return `NoAction` for everything. |
| **Responsible AI** | Tell responders which text was written by AI. Keep humans accountable for production changes. |

### Extensions

- **Notification**: post approvals to Teams or Slack with Approve/Reject buttons that call `POST /incidents/{id}/approval`.
- **Runbooks from MCP**: load runbooks with `ReadResourceAsync("runbook://…")` from the 13.1 server instead of `Runbooks.For`.
- **Agent memory**: add the outcomes of similar past incidents (the RAG pattern from Module 10.1) to the planner's prompt.
- **Parallel investigation**: fan out to a logs specialist and a deployments specialist, then fan in the reports (workflow fan-out/fan-in edges).
- **LLM-as-judge**: score the status updates with a second model against a rubric (clarity, no leaked log text, under 100 words).
