---
title: Agents
description: Register and manage AI agents in Casdoor.
keywords: [agent, AI, LLM, A2A]
authors: [hsluoyz]
---

**Agents** are AI agent endpoints registered in Casdoor. Each agent record stores the connection details Casdoor needs to route requests to or authenticate against an external AI agent service.

:::tip Try it on a hosted instance
[Casdoor Cloud](https://www.casdoor.com/pricing?utm_source=casdoor.ai&utm_medium=docs&utm_content=agents) gives you a dedicated Casdoor instance that we host and keep upgraded, from $9/month with no per-user fees. Register your agents and their MCP servers there without running Casdoor yourself. New accounts get $4 in free credit to try it.
:::

## Agent properties

| Field | Description |
|-------|-------------|
| **Name** | Unique identifier for the agent within the organization |
| **Display name** | Human-readable label shown in the UI |
| **Listening URL** | The agent's endpoint URL |
| **Token** | Bearer token used to authenticate requests to the agent |
| **Application** | The Casdoor application this agent is associated with |
| **Manager** | The user responsible for the agent. If the manager is deleted or forbidden, the agent shows as **Orphaned** |
| **Is forbidden** | Stops the agent at once |
| **Expire time** | After this time, the agent can no longer act |

A disabled or expired agent can't use its existing tokens, start [CIBA](/docs/how-to-connect/oauth#ciba) requests or use the users' [connected accounts](/docs/agent/token-vault). See [AI connections](/docs/agent/ai-connections) for what acts for your users, and [SSF event streams](/docs/agent/ssf) to tell the systems that trust the agent's tokens.

To keep what an agent can do small, give it [a token for one task](/docs/how-to-connect/oauth#task-tokens), let your APIs and RAG retrievers ask Casdoor with the [AuthZEN decision API](/docs/agent/authzen), and [block high-risk tools after it reads untrusted content](/docs/agent/untrusted-content). Workloads such as CI jobs and Kubernetes pods sign in with [federated credentials](/docs/how-to-connect/oauth#federated-credentials) instead of a client secret.

To let agents find and call each other, publish [signed A2A agent cards](/docs/agent/a2a) and choose which agents may call each one. To let websites tell your agents from scrapers, have Casdoor [sign their requests with Web Bot Auth](/docs/agent/web-bot-auth).

## Managing agents

Navigate to **Agents** in the Casdoor sidebar to view, create, and manage agents.

Each agent is scoped to an organization. Only users with admin privileges for that organization can add or edit agents.
