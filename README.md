# Module 14.1 – Incident Response Multi-Agent System

A hands-on lab series in which you build an **agentic AI application** in .NET 10. A monitoring alert arrives, and the system does the rest:

- specialist agents **triage** the alert, **investigate** with read-only tools and **plan** a fix from the team runbook;
- a **deterministic policy** decides what may be automated;
- a **human approves** risky actions;
- the system **remediates**, **verifies** recovery and **writes the status update**.

It uses the same Northwind Retail incident as Module 13.1: a deployment of `checkout-api` broke 12% of checkouts. In Module 13.1 a person asked an AI assistant for help. Here the system responds to the alert on its own and asks a person only when it must.

## What you will learn

- Building agents with **Microsoft Agent Framework**: instructions, sessions, token usage, output caps.
- **Structured output**: agents that return typed C# records instead of prose.
- **Tool calling** with least privilege, call budgets, untrusted-data handling and a verifier loop.
- **Deterministic guardrails**: a policy engine that blocks a real prompt-injection attack and auto-approves only low-risk actions.
- **Workflow orchestration** with conditional branches and a **human-in-the-loop** request port.
- **Fail-safe design**: broken model output leads to escalation, never to action.
- A **real-time alert intake API**: webhook, deduplication, background processing, asynchronous approvals, approval timeouts.
- **Testing agents** with a scripted model (31 tests in a few seconds) and **evaluating** them with a real model.
- **MCP integration**: the same agents running against the Module 13.1 Platform Ops MCP server, with its roles, audit and confirmation.

## Software

| Software | Version | Purpose |
|---|---|---|
| .NET SDK | 10.0 | All projects |
| Microsoft.Agents.AI, .OpenAI, .Workflows | 1.29.0 | Agents and workflows |
| Microsoft.Extensions.AI.OpenAI | 11.1.0 | `IChatClient` for OpenAI-compatible providers |
| ModelContextProtocol | 2.5.0 | MCP client (Lab 10) |
| A chat model | Groq `openai/gpt-oss-20b` (recommended), OpenAI `gpt-4.1-mini`, or Ollama `qwen2.5:3b` | The agents |
| Docker Desktop | Latest | Only for Ollama |
| Module 13.1 server | – | Only for the MCP part of Lab 10 |

> **Model speed.** One incident makes 5–8 model calls. With Groq it takes seconds; with Ollama on a laptop CPU it takes several minutes. The tests (Labs 02–09) need no model at all.

## Labs

| Lab | Title | Key concept |
|---|---|---|
| [00](Labs/00-Project-Overview.md) | Project Overview | Agents vs workflow vs policy |
| [01](Labs/01-Environment-And-Solution.md) | Environment and Solution | Providers, cost and speed |
| [02](Labs/02-Incident-Domain-And-Ops-Gateway.md) | Incident Domain and Ops Gateway | Immutable case record, gateway boundary |
| [03](Labs/03-Agent-Foundation.md) | Agent Foundation | Agents, sessions, tokens, output caps |
| [04](Labs/04-Triage-Agent.md) | Triage Agent | Structured output |
| [05](Labs/05-Investigator-Agent.md) | Investigator Agent | Tools, budgets, untrusted data, verifier loop |
| [06](Labs/06-Planner-And-Policy.md) | Planner and Policy | Runbook grounding, deterministic guardrails |
| [07](Labs/07-Workflow-And-Human-Approval.md) | Workflow and Human Approval | Executors, conditional edges, request ports |
| [08](Labs/08-Testing-Agents-And-Fail-Safe-Design.md) | Testing Agents and Fail-Safe Design | Scripted models, failure modes |
| [09](Labs/09-Real-Time-Alert-Intake-Api.md) | Real-Time Alert Intake API | Dedup, queues, async approvals, timeouts |
| [10](Labs/10-Evaluation-Mcp-And-Production.md) | Evaluation, MCP Integration and Production | Evals, MCP, go-live checklist |

## How to use these labs

- Each lab has the same seven sections: Context, Goal, Prerequisites, Step-by-Step Practice, Execution, Expected Output and Verification.
- Copy each code block into the file named above it. **"File:"** means create the file; **"Replace the entire file:"** means overwrite it.
- There is no solution folder: you build the system yourself, lab by lab. Every lab ends with a build or a test run that must pass.
- Expected outputs of model calls come from real runs with Ollama `qwen2.5:3b` on a laptop CPU. Your wording, timings and sometimes decisions will differ; the labs explain what to look for.
- Never write a real API key into a file. Use environment variables.

## Time

| Labs | Time |
|---|---|
| 00–02 | 1.5 h |
| 03–05 | 2.5 h |
| 06–08 | 3 h |
| 09–10 | 3 h |

## Related modules

- [Module 10.1 – Question Bank RAG Application](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module10.1.QuestionbankRAGApplication): `IChatClient` and providers.
- [Module 13.1 – Platform Ops MCP Server](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.Module13.1.PlatformOpsMCPServer): the MCP server this system connects to in Lab 10.
- [LearnPath](https://github.com/IDCoder-in/IDCoder.EnterpriseAI.LearnPath): the full learning path.
