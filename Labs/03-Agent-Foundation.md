# Lab 03 – Agent Foundation

## 1. Context

Microsoft Agent Framework builds agents on top of `IChatClient`, the provider-neutral chat abstraction from `Microsoft.Extensions.AI` that you used in Module 10.1. The layers are:

| Layer | Type | What it adds |
|---|---|---|
| Provider SDK | `OpenAI.Chat.ChatClient` | HTTP calls to Groq, OpenAI or Ollama (all speak the OpenAI API) |
| Chat abstraction | `IChatClient` | One interface for every provider; middleware (logging, caching, tool calling) |
| Agent | `AIAgent` (here `ChatClientAgent`) | A name, instructions, tools, sessions, structured output, an automatic tool-calling loop |
| Your agent class | `TriageAgent`, `PlannerAgent`, … | A typed method for one job, such as `TriageAsync(Alert) → TriageResult` |

### Concepts in this lab

- **Instructions** (the system prompt) define the agent's role and rules. Each agent in this system has *narrow* instructions for one job. Narrow agents are easier to test, cheaper to run and harder to misuse than one "do everything" agent.
- **Sessions.** An agent is stateless; an `AgentSession` holds one conversation. Two questions in the same session share context ("it" refers to the earlier answer). Every incident in this system uses fresh sessions, so one incident's data never leaks into another's.
- **Tokens** are the unit of cost and of time. Every response carries `Usage` (input and output tokens). Input tokens grow with the instructions, the conversation and the tool results; output tokens are what the model writes.
- **Temperature** controls randomness. Operations work needs *consistent* answers, so every agent here uses 0.1.
- **Output caps** (`MaxOutputTokens`) bound the cost and time of a single call. Lab 07 shows the price of setting one too low.

`AgentFactory` puts these shared settings in one place, so all four agents follow the same rules. `AgentOutput<T>` returns every result together with its cost (time and tokens). Lab 07 shows that cost on every step of the incident timeline, because in production you will need to explain both what an incident cost and how long it took.

## 2. Goal

- Create `IChatClient` for Groq, OpenAI or Ollama from environment variables.
- Create agents with shared settings and measure each call.
- Run a two-turn conversation in one session with the `hello` command.

## 3. Prerequisites

- Lab 02 completed.
- One provider from Lab 01 available in this terminal (`$env:GROQ_API_KEY`, `$env:OPENAI_API_KEY`, or Ollama running).

## 4. Step-by-Step Practice

### Step 1 – The chat client factory

**File:** `src/IncidentResponse.Agents/AI/ChatClientFactory.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

namespace IncidentResponse.Agents.AI;

public static class ChatClientFactory
{
    /// <summary>Groq if GROQ_API_KEY is set, then OpenAI if OPENAI_API_KEY is set, otherwise local Ollama.</summary>
    public static (IChatClient Client, string Description) Create()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
        {
            return (OpenAICompatible("openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1"), "Groq openai/gpt-oss-20b");
        }

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
        {
            return (OpenAICompatible("gpt-4.1-mini", openAiKey, null), "OpenAI gpt-4.1-mini");
        }

        string model = Environment.GetEnvironmentVariable("OLLAMA_CHAT_MODEL") ?? "qwen2.5:3b";
        return (OpenAICompatible(model, "ollama", "http://localhost:11434/v1"), $"Ollama {model}");
    }

    private static IChatClient OpenAICompatible(string model, string key, string? endpoint)
    {
        var options = new OpenAIClientOptions { NetworkTimeout = TimeSpan.FromMinutes(10) };
        if (endpoint is not null)
        {
            options.Endpoint = new Uri(endpoint);
        }

        return new ChatClient(model, new ApiKeyCredential(key), options).AsIChatClient();
    }
}
```

All three providers use the same OpenAI client with a different endpoint and key. Ollama ignores the key, but the SDK requires one. The ten-minute network timeout protects slow CPU inference; with Groq a call takes seconds.

### Step 2 – The agent factory and measured runs

**File:** `src/IncidentResponse.Agents/AI/AgentFactory.cs`

```csharp
using System.Diagnostics;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Agents.AI;

/// <summary>What an agent call produced, plus what it cost: tokens and wall-clock time.</summary>
public sealed record AgentOutput<T>(T Value, UsageDetails? Usage, TimeSpan Elapsed)
{
    public string Cost => $"{Elapsed.TotalSeconds:0.0}s, {Usage?.InputTokenCount ?? 0} in / {Usage?.OutputTokenCount ?? 0} out tokens";
}

public static class AgentFactory
{
    /// <summary>
    /// Creates an agent with the settings every agent in this system shares: a low temperature for consistent
    /// answers and a cap on output tokens so that one call cannot run (and bill) without limit.
    /// </summary>
    public static AIAgent Create(IChatClient chat, string name, string instructions, int maxOutputTokens, IList<AITool>? tools = null) =>
        chat.AsAIAgent(new ChatClientAgentOptions
        {
            Name = name,
            ChatOptions = new ChatOptions
            {
                Instructions = instructions,
                MaxOutputTokens = maxOutputTokens,
                Temperature = 0.1f,
                Tools = tools,
            },
        });

    /// <summary>Runs an agent and measures it.</summary>
    public static async Task<AgentOutput<string>> RunMeasuredAsync(this AIAgent agent, string message, CancellationToken cancellationToken = default)
    {
        var stopwatch = Stopwatch.StartNew();
        AgentResponse response = await agent.RunAsync(message, cancellationToken: cancellationToken);
        return new(response.Text, response.Usage, stopwatch.Elapsed);
    }

    /// <summary>Runs an agent with structured output (the reply is JSON that matches <typeparamref name="T"/>) and measures it.</summary>
    public static async Task<AgentOutput<T>> RunMeasuredAsync<T>(this AIAgent agent, string message, CancellationToken cancellationToken = default)
    {
        var stopwatch = Stopwatch.StartNew();
        AgentResponse<T> response = await agent.RunAsync<T>(message, cancellationToken: cancellationToken);
        return new(response.Result, response.Usage, stopwatch.Elapsed);
    }
}
```

- `AsAIAgent(...)` turns any `IChatClient` into a `ChatClientAgent`. It also adds automatic tool calling: when the model asks for a tool, the agent calls it and sends the result back, in a loop, until the model writes an answer.
- `RunAsync<T>` asks for **structured output**: the framework sends a JSON schema of `T` and deserializes the reply. You will use it in Lab 04.

### Step 3 – Console helpers and the `hello` command

**File:** `src/IncidentResponse.Cli/Display.cs`

```csharp
using System.Text.Json;

namespace IncidentResponse.Cli;

public static class Display
{
    private static readonly JsonSerializerOptions Options = new(JsonSerializerDefaults.Web) { WriteIndented = true };

    public static void Json(object? value) => Console.WriteLine(JsonSerializer.Serialize(value, Options));

    public static void Step(string title, string cost)
    {
        Console.ForegroundColor = ConsoleColor.Cyan;
        Console.WriteLine($"\n== {title} ({cost})");
        Console.ResetColor();
    }
}
```

**File:** `src/IncidentResponse.Cli/Commands/HelloCommand.cs`

```csharp
using IncidentResponse.Agents.AI;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

namespace IncidentResponse.Cli.Commands;

/// <summary>Lab 03: a first agent, a two-turn conversation in one session, and what each turn cost.</summary>
public static class HelloCommand
{
    public static async Task RunAsync(IChatClient chat)
    {
        AIAgent agent = AgentFactory.Create(chat, "sre-assistant",
            "You are a concise site reliability engineering assistant. Answer in at most two sentences.", maxOutputTokens: 200);

        // A session keeps the conversation, so the second question can say "it".
        AgentSession session = await agent.CreateSessionAsync();
        string[] questions =
        [
            "What is a deployment rollback?",
            "When is it a better first step than restarting the service?",
        ];

        foreach (string question in questions)
        {
            var stopwatch = System.Diagnostics.Stopwatch.StartNew();
            AgentResponse response = await agent.RunAsync(question, session);
            var output = new AgentOutput<string>(response.Text, response.Usage, stopwatch.Elapsed);
            Display.Step($"You: {question}", output.Cost);
            Console.WriteLine(output.Value);
        }
    }
}
```

### Step 4 – The CLI entry point

**Replace the entire file:** `src/IncidentResponse.Cli/Program.cs`

```csharp
using IncidentResponse.Agents.AI;
using IncidentResponse.Cli.Commands;

string command = args.FirstOrDefault()?.ToLowerInvariant() ?? "help";

var (chat, model) = ChatClientFactory.Create();
Console.WriteLine($"Model: {model}.");

switch (command)
{
    case "hello":
        await HelloCommand.RunAsync(chat);
        break;
    default:
        Console.WriteLine("Usage: dotnet run -- hello");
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
dotnet run -- hello
```

## 6. Expected Output

A real run with Ollama `qwen2.5:3b` on a laptop CPU (Groq prints `Groq openai/gpt-oss-20b` and finishes in about two seconds):

```text
Model: Ollama qwen2.5:3b. Platform: simulated.

== You: What is a deployment rollback? (17.8s, 35 in / 28 out tokens)
A deployment rollback is the process of reverting changes made during a deployment to a previous state to revert any issues that may have arisen.

== You: When is it a better first step than restarting the service? (26.7s, 84 in / 52 out tokens)
A deployment rollback is often a better first step than restarting the service when the issue is not related to the service itself, such as configuration errors or database issues, rather than a problem within the service's code or configuration that would be resolved by simply restarting.
```

Look critically at the output:

- **The session works.** The second question says "it", and the agent knows it means a rollback. Input tokens grew from 35 to 84 because the first exchange was sent again.
- **The second answer is muddled.** A rollback is the better first step precisely *when the problem is in the service's code or configuration that just changed*. A 3B model on CPU gives plausible-sounding but confused answers. Groq's larger model answers this correctly. This is why later labs never act on a model's answer without a typed structure, a runbook, a policy and a human.
- **Time matters.** Eighteen seconds for 28 tokens on CPU means a full incident takes minutes. Keep this in mind when you set output caps and timeouts.

## 7. Verification

1. `dotnet run -- hello` prints the model name, two answers and a cost line for each.
2. The second answer refers to rollbacks without you repeating the word, which proves the session carries context.
3. Change `HelloCommand` to call `agent.RunAsync(question)` without the session and run again. The second answer no longer knows what "it" is. Undo the change.
4. Explain why each incident in this system uses a new session. (Isolation: one incident's data, including any injected text, must never influence another.)

Next: [Lab 04 – Triage Agent](04-Triage-Agent.md)
