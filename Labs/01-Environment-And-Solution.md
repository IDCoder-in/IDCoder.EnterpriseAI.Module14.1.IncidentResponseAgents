# Lab 01 – Environment and Solution

## 1. Context

An agentic system has two very different kinds of code:

- **Deterministic code**: the platform gateway, the policy, the workflow, the API. It runs in microseconds, and unit tests prove that it behaves.
- **Model calls**: triage, investigation, planning and status updates. They take seconds and cost tokens, and their answers vary.

This lab sets up both: the .NET solution and a chat-model provider. The provider choice matters more than in a chatbot. One incident makes **5 to 8 model calls**, and the investigator's calls carry tool schemas and tool results. On a laptop CPU with Ollama, one incident takes several minutes; on Groq it takes seconds.

| Provider | Model used | Speed for one incident | Cost | Notes |
|---|---|---|---|---|
| **Groq** (recommended) | `openai/gpt-oss-20b` | ~10–20 s | Free tier | Fast, good at tools and JSON |
| **OpenAI** | `gpt-4.1-mini` | ~15–30 s | Paid | Most reliable structured output |
| **Ollama** (local) | `qwen2.5:3b` | ~3–10 min on CPU | Free | Private and offline, but slow, and a 3B model makes more mistakes. Lab 08 uses those mistakes. |

The code picks the first provider that is configured: `GROQ_API_KEY`, then `OPENAI_API_KEY`, then Ollama.

## 2. Goal

- Install and check the tools.
- Configure one chat provider.
- Create the `IncidentResponse` solution with five projects, their references and packages.

## 3. Prerequisites

- Windows 10/11, macOS or Linux with PowerShell 7 (`pwsh`).
- Docker Desktop if you use Ollama.

## 4. Step-by-Step Practice

### Step 1 – .NET 10 SDK

Install from https://dotnet.microsoft.com/download/dotnet/10.0 and check:

```powershell
dotnet --version
```

### Step 2 – A chat provider

**Option A – Groq (recommended).** Create a free API key at https://console.groq.com and set it **in your terminal session only**:

```powershell
$env:GROQ_API_KEY = "<your key>"
```

**Option B – OpenAI.** `$env:OPENAI_API_KEY = "<your key>"`.

**Option C – Ollama.** If you completed earlier modules you have the `learnpath-ollama` container:

```powershell
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

Otherwise create it first: `docker run -d --name learnpath-ollama -p 11434:11434 -v learnpath-ollama:/root/.ollama ollama/ollama`. To try another local model, set `$env:OLLAMA_CHAT_MODEL`, for example `llama3.2:3b`.

> **Never write a real API key into source code, `appsettings.json` or these lab files.** Environment variables (or `dotnet user-secrets`) keep keys out of Git. Each new terminal needs the variable again.

### Step 3 – Create the solution

<!-- verify:run -->
```powershell
New-Item -ItemType Directory -Force C:\LearnPath\Module14.1\IncidentResponse | Out-Null
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet new sln -n IncidentResponse
dotnet new gitignore
dotnet new classlib -n IncidentResponse.Core    -o src/IncidentResponse.Core    -f net10.0
dotnet new classlib -n IncidentResponse.Agents  -o src/IncidentResponse.Agents  -f net10.0
dotnet new console  -n IncidentResponse.Cli     -o src/IncidentResponse.Cli     -f net10.0
dotnet new web      -n IncidentResponse.Api     -o src/IncidentResponse.Api     -f net10.0
dotnet new xunit    -n IncidentResponse.Tests   -o tests/IncidentResponse.Tests -f net10.0
dotnet sln add src/IncidentResponse.Core src/IncidentResponse.Agents src/IncidentResponse.Cli src/IncidentResponse.Api tests/IncidentResponse.Tests
Remove-Item src/IncidentResponse.Core/Class1.cs, src/IncidentResponse.Agents/Class1.cs, tests/IncidentResponse.Tests/UnitTest1.cs
```

On .NET 10, `dotnet new sln` creates `IncidentResponse.slnx`, the XML solution format.

### Step 4 – Project references

The dependencies point one way: Core knows nothing about AI; Agents builds on Core; the hosts (Cli, Api) and the tests use both.

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet add src/IncidentResponse.Agents reference src/IncidentResponse.Core
dotnet add src/IncidentResponse.Cli   reference src/IncidentResponse.Core src/IncidentResponse.Agents
dotnet add src/IncidentResponse.Api   reference src/IncidentResponse.Core src/IncidentResponse.Agents
dotnet add tests/IncidentResponse.Tests reference src/IncidentResponse.Core src/IncidentResponse.Agents src/IncidentResponse.Api
```

### Step 5 – Packages

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet add src/IncidentResponse.Agents package Microsoft.Agents.AI --version 1.29.0
dotnet add src/IncidentResponse.Agents package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add src/IncidentResponse.Agents package Microsoft.Agents.AI.Workflows --version 1.29.0
dotnet add src/IncidentResponse.Agents package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add src/IncidentResponse.Agents package ModelContextProtocol --version 2.5.0
dotnet add tests/IncidentResponse.Tests package Microsoft.AspNetCore.Mvc.Testing --version 10.0.16
```

| Package | Why |
|---|---|
| `Microsoft.Agents.AI` | Microsoft Agent Framework: `AIAgent`, `ChatClientAgent`, sessions, structured output. |
| `Microsoft.Agents.AI.OpenAI` | Agent helpers for OpenAI-compatible endpoints (Groq, OpenAI and Ollama all speak this API). |
| `Microsoft.Agents.AI.Workflows` | Graph workflows: executors, edges, request ports for human input, events. |
| `Microsoft.Extensions.AI.OpenAI` | `IChatClient` over the OpenAI SDK. This is the same abstraction as in Module 10.1. |
| `ModelContextProtocol` | The MCP client for Lab 10 (connecting to the Module 13.1 server). |
| `Microsoft.AspNetCore.Mvc.Testing` | In-memory hosting of the API for integration tests (Lab 09). |

> **Agent Framework and Semantic Kernel.** Microsoft Agent Framework is the successor to the agent features of Semantic Kernel and AutoGen. It is built on `Microsoft.Extensions.AI`, so anything that implements `IChatClient` can power an agent. You will use that in Lab 08 to plug in a scripted test model.

## 5. Execution

<!-- verify:run -->
```powershell
Set-Location C:\LearnPath\Module14.1\IncidentResponse
dotnet build
```

Then check the provider:

```powershell
"groq   : " + [bool]$env:GROQ_API_KEY
"openai : " + [bool]$env:OPENAI_API_KEY
try { "ollama : " + ((Invoke-RestMethod http://localhost:11434/api/tags).models.name -join ", ") } catch { "ollama : not running" }
```

## 6. Expected Output

```text
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

```text
groq   : True
openai : False
ollama : qwen2.5:3b, llama3.2:3b, bge-m3:latest
```

At least one provider must be usable before Lab 03.

## 7. Verification

1. `dotnet sln list` shows the five projects.
2. `dotnet list src/IncidentResponse.Agents package` shows the five packages at the versions above.
3. `Get-ChildItem C:\LearnPath\Module14.1 -Recurse -File | Select-String -Pattern "gsk_|sk-" -List` finds nothing: no key is stored in a file.

Next: [Lab 02 – Incident Domain and Ops Gateway](02-Incident-Domain-And-Ops-Gateway.md)
