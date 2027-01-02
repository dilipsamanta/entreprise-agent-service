# 6. Architecture

[Home](../README.md) · Previous: [Security and governance](05-security-and-governance.md) · Next: [Roadmap and open decisions](07-roadmap-and-decisions.md)

This page is for engineers. It describes a starting design, not a final one.

![Publishing teams and client apps connect to a control plane, gateway, runtime, and shared services on Kubernetes](images/architecture.svg)

## Main parts

| Part | Job |
|---|---|
| **Publishing pipeline** | Validates the manifest, scans the package, signs it, and deploys it through GitOps |
| **Evaluation service** | Runs test sets in isolation and stores results for each version |
| **Registry** | Source of truth for items, versions, owners, scores, and cost |
| **Access and policy** | Stores access conditions and budgets, and supplies rules to the gateway |
| **Agent gateway** | Entry point for calls: identity, authorization, limits, routing, and metering |
| **Model gateway** | Holds model keys, routes requests, and records token cost |
| **Tool gateway** | Lets each agent reach only its approved tools |
| **State and queue** | Stores sessions and long-running tasks |
| **Observability** | Traces, logs, and quality signals |
| **Cost ledger** | Combines usage records, applies credits, and exports to chargeback |

The three gateways are separate *jobs*. One product may handle more than one of them.

## The contract for provider teams

An agent or tool can use any language or framework if it:

1. ships as a container image with a manifest, including its access conditions
2. uses a standard protocol: **A2A** for agents, **MCP** for tools
3. reaches models and other items only through the gateways
4. passes the request's identity and tracking context to every further call
5. reports health and supports cancellation

Skills ship as versioned, signed packages instead of containers.

Platform libraries should handle most of points 3 to 5. The gateway must also verify the context, because a provider's code could drop or change it. A signed, short-lived token is one way to do this.

## Kubernetes design

- **Isolation:** one namespace for each app, with quotas and network access denied by default
- **Forced routing:** network rules block direct calls between agents and to model providers, so metering can't be bypassed
- **Scaling:** scale on queue length or traffic, and down to zero where slower first responses are acceptable
- **Untrusted code:** agents that generate and run code get stronger sandboxing, such as gVisor or Kata Containers
- **Deployment:** start with a Helm template, and add a custom operator only when there are enough items to justify it

## Usage record

Every call produces one record. The cost ledger builds receipts and monthly totals from these.

| Field | Example |
|---|---|
| `trace_id` | shared by every call in the request |
| `call_id`, `parent_call_id` | links a call to the one that caused it, if an agent calls another |
| `caller_bu_id`, `caller_app_id` | `BU-010`, `APP-1007` (Support assistant) |
| `origin_bu_id`, `origin_app_id` | The app that pays. Same as the caller, unless one agent calls another. |
| `provider_bu_id`, `provider_app_id` | `BU-030`, `APP-1088` (Orders app) |
| `item`, `version` | `order-lookup`, `2.1.0` |
| `user_id`, `customer_id` | `customer:84121` for both here. They differ when an employee helps a customer. |
| `permissions`, `approval_id` | `orders.read`, and no approval needed |
| `model_cost`, `compute_cost`, `other_cost` | `0.00`, `0.02`, `0.00` |
| `status` | `success` |

Each record holds only that call's **own** cost. Totals come from adding up the records that share a `trace_id`, so nested calls aren't counted twice.

## Build or reuse

Reuse the general infrastructure, and build only what is specific to us.

| Need | Approach | Candidates to evaluate |
|---|---|---|
| Registry | **Evaluate before building** | agentregistry |
| Agent and tool gateway | Reuse | agentgateway |
| Agent runtime on Kubernetes | Reuse, or use plain Deployments | kagent |
| Model gateway | Reuse | LiteLLM, agentgateway |
| Traces and evaluation data | Reuse | Langfuse, OpenTelemetry |
| Org → BU → App access rules | **Build** | |
| Verified evaluation and trust levels | **Build**, using existing test tools | |
| Cost ledger and chargeback export | **Build** | |

### What we know so far

This comes from a brief web search in December 2026, not hands-on testing. Check features, licenses, and maturity before choosing.

- **[agentregistry](https://www.cncf.io/projects/agentregistry/)** is the closest match to our registry idea. It catalogs agents, MCP servers, and skills, and is listed as a CNCF Sandbox project, which is an early stage. Approval workflows and access control appear to be part of a commercial add-on.
- **[agentgateway](https://agentgateway.dev/blog/2026-03-12-agentgateway-v1.0/)** supports A2A and MCP. It reached version 1.0 in March 2026 and is [hosted by the Agentic AI Foundation](https://aaif.io/blog/six-months-in-the-aaif-agentgateway-s-community-takes-off).
- **[kagent](https://www.cncf.io/blog/2025/08/19/celebrating-100-days-of-kagent/)** runs agents on Kubernetes and is also a CNCF Sandbox project.
- **[A2A 1.0](https://raw.githubusercontent.com/a2aproject/A2A/main/docs/announcing-1.0.md)** is the protocol's first stable version and supports signed descriptions of agents. A signature shows who published an agent, [not that its claims are true](https://arxiv.org/pdf/2611.18887), so we still need our own evaluation.
- **[Langfuse](https://langfuse.com/resources/engineering/open-source-llm-observability)** can be self-hosted with an MIT-licensed core, but some enterprise features need a paid license.

Managed agent platforms from our cloud provider should be compared as well, especially if we use only one cloud.
