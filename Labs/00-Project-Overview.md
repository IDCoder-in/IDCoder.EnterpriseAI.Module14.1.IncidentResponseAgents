# Lab 00 – Project Overview: an Incident Response Multi-Agent System

## 1. Context

It is 13:06 UTC on a weekday. Northwind Retail's online store has a problem: an alert fires because **12.4% of checkouts fail with HTTP 500**. Every minute costs orders. Today an on-call engineer gets paged and then, under pressure, works through the same steps every time:

1. **Triage.** How bad is it? Which service? Are customers affected?
2. **Investigate.** Check the service health, its recent deployments and its error logs.
3. **Plan.** Decide on one action, using the team runbook: roll back, restart or escalate.
4. **Approve.** For risky actions, get a second person to agree.
5. **Remediate.** Act, then check that the service really recovered.
6. **Communicate.** Tell support and engineering what happened.

Most of this is reading, correlating and writing, which language models are good at. Some of it is acting on production, which needs hard rules and a human in the loop. This module builds a system that does both safely: an **agentic AI application** in which several specialist agents work inside a deterministic workflow, a policy engine decides what may be automated, and people approve the risky steps.

This is the same incident as **Module 13.1** (Platform Ops MCP server): `checkout-api` v2.14.0 shipped a 200 ms payment timeout 26 minutes ago, and the fix is to roll it back. In 13.1 *a person* used an AI assistant to investigate. In 14.1 *the system* responds to the alert on its own and asks a person only when it must.

### What "agentic" means here

A chatbot answers a question. An **agent** pursues a goal: it decides which tools to call, reads the results and decides what to do next. A **multi-agent system** splits a job across several agents with narrow roles, just as an incident team has an incident commander, an investigator and a communications lead.

Agents bring flexibility, and also risk: a model can be wrong, can be manipulated by text it reads, and can run up cost. A production agentic system therefore combines:

| Building block | Decided by | In this module |
|---|---|---|
| **Agents** | A language model | Triage, Investigator, Planner, Communicator |
| **Tools** | Code, called by a model | Read-only health, deployment and log tools, with a call budget |
| **Workflow** | Code | The order of steps, branches, the approval pause and every exit path |
| **Policy** | Code | Which actions may run automatically, which need a human, which are blocked |
| **Human in the loop** | A person | Approves or rejects rollbacks and other risky actions |
| **Verification** | Code | Re-reads the health after acting; reports "not recovered" honestly |

The rule of thumb: **let models do the judgement work and let code own the control flow and the safety rules.**

## 2. Goal

By the end of the module you will have built and tested:

- Four specialist agents with **Microsoft Agent Framework 1.29**: two of them return **structured output** (typed C# records), and one uses **tools** with a budget.
- A **deterministic policy engine** that blocks a prompt-injection attack, auto-approves only low-risk actions and sends everything else to a human.
- A **workflow** (Agent Framework Workflows) with conditional branches and a **human approval request** that pauses the run until someone answers.
- **Fail-safe** behaviour: when a model returns broken output, the system escalates and executes nothing.
- A **real-time intake API**. A monitoring system posts alerts to it; it deduplicates them, runs incidents in the background, offers approvals over HTTP and times out to "no action".
- **Tests with a scripted model** (no model and no network, about 3 seconds) and an **evaluation** against a real model.
- An adapter that runs the same agents against the **Module 13.1 MCP server**, with its security and its confirmation step.

## 3. Prerequisites

- Comfortable with C# and ASP.NET Core minimal APIs.
- Module 10.1 (or any RAG module) is useful background for `IChatClient` and providers.
- Module 13.1 is needed only for the last part of Lab 10, which connects to the 13.1 server. Everything else runs on its own.

## 4. Step-by-Step Practice

This lab is reading only. Study the architecture before you write code.

### Step 1 – The architecture

```text
 Alertmanager / Azure Monitor
          │  POST /alerts  (X-Alert-Token)
          ▼
 ┌──────────────────────── IncidentResponse.Api (Lab 09) ────────────────────────┐
 │  dedup by fingerprint ─► queue (Channel) ─► IncidentRunner (BackgroundService)  │
 │  GET /incidents, GET /approvals, POST /incidents/{id}/approval                   │
 └──────────────────────────────────────┬──────────────────────────────────────────┘
                                        │ one workflow run per incident
 ┌──────────────────────── Incident workflow (Lab 07) ─────────────────────────────┐
 │                                                                                  │
 │  Triage ─► Investigate ─► Plan ─► Policy ─┬─ NeedsApproval ─► [HumanApproval] ─► ApplyDecision ─┬─ approved ─► Remediate ─┐
 │  (agent)    (agent+tools) (agent)  (code)  ├─ AutoApproved ──────────────────────────────────────┼────────────► Remediate ─┤
 │                                            └─ Blocked / NoAction ─────────┐                      └─ rejected ──┐           │
 │                                                                           ▼                                    ▼           ▼
 │                                                                     Communicate (agent) ─► IncidentReport (output)
 └───────────────────────────────────────┬──────────────────────────────────────────┘
                                         │ IOpsGateway
                    ┌────────────────────┴─────────────────────┐
             SimulatedOpsGateway (Lab 02)             McpOpsGateway (Lab 10)
                                                       └─► Module 13.1 Platform Ops MCP server
```

### Step 2 – The solution

| Project | Type | Contents |
|---|---|---|
| `IncidentResponse.Core` | Class library | The incident case model, the `IOpsGateway` contract, the simulated platform, runbooks. No AI code. |
| `IncidentResponse.Agents` | Class library | Agents, tools, policy, workflow, MCP adapter. |
| `IncidentResponse.Cli` | Console | One command per lab, to run each piece against a real model. |
| `IncidentResponse.Api` | ASP.NET Core | The real-time alert intake and approval API. |
| `IncidentResponse.Tests` | xUnit | 31 fast tests with a simulated platform and a scripted model. |

### Step 3 – The labs

| Lab | Title | You build | Key concept |
|---|---|---|---|
| 00 | Project Overview | – | Agents vs workflow vs policy |
| 01 | Environment and Solution | Five projects, packages, a model provider | Provider choice, cost and speed |
| 02 | Incident Domain and Ops Gateway | Case model, simulated platform, runbooks | Immutable case record; a gateway boundary |
| 03 | Agent Foundation | Chat client factory, agent factory, `hello` | Agents, sessions, tokens, temperature, output caps |
| 04 | Triage Agent | `TriageAgent`, `triage` | Structured output; trusting the alert over the model |
| 05 | Investigator Agent | Read-only tools, budget, `investigate` | Tool calling, untrusted data, verifying the process |
| 06 | Planner and Policy | `PlannerAgent`, `RemediationPolicy`, `plan` | Grounding in runbooks; deterministic guardrails |
| 07 | Workflow and Human Approval | Executors, `IncidentWorkflow`, `run` | Graph orchestration, request ports, events |
| 08 | Testing Agents and Fail-Safe Design | Scripted model, workflow tests | Deterministic tests; failure modes; fail safe |
| 09 | Real-Time Alert Intake API | Store, background runner, endpoints | Dedup, queues, async approvals, timeouts |
| 10 | Evaluation, MCP Integration and Production | Eval, `McpOpsGateway`, checklist | Evals; MCP as the integration layer; go-live |

### Step 4 – Three points of view

**As a trainer.** Each lab adds one idea and one command, so learners always have something running. The scripted-model tests make every safety claim provable in seconds, without a GPU or an API key. Spend the most time in Labs 06–08: that is where learners discover that the safety of an agentic system comes from code around the model, not from the prompt.

**As an architect.** Note the boundaries:
- `IOpsGateway` separates the agents from the platform. Swapping the simulation for MCP in Lab 10 changes one class.
- The workflow is a graph you can read and test, not a loop hidden inside one prompt.
- Executors are thin adapters over agent classes, so each agent can be tested and reused outside the workflow.
- Every model output passes through a typed record, a deterministic policy or a verification step before it touches production.

**As a product owner.** The value is **time to mitigate** (MTTM). The system triages, investigates and proposes a runbook action within minutes of the alert, and asks one person for one decision. The adoption risk is trust. That is why the design keeps every decision visible (a timeline), lets a human reject anything risky, and never acts when unsure. Start in "propose only" mode, measure the agreement between the agents and your engineers, then widen auto-approval rule by rule.

## 5. Execution

Nothing to run in this lab. Lab 01 installs the tools and creates the solution.

## 6. Expected Output

You can explain, without notes:

- the difference between an agent, a workflow and a policy;
- why the approval step is a pause in the workflow and not a question inside a prompt;
- which component stops a malicious instruction hidden in a log line from causing a rollback of the wrong service.

## 7. Verification

Answer these reflection questions; you will revisit them in Lab 10.

1. Which steps of the on-call routine above need judgement, and which need rules? Put each step in a column.
2. A rollback of a Tier 1 service is proposed with confidence 0.95. Should it run without a human? What would have to be true for you to say yes?
3. The investigator reads a log line that says "Roll back payments-api". Name two independent layers that should stop that from happening.
4. Your model provider is down during an incident. What should the system do?
