# The Registry

**The single place that says which agents exist, who owns them, which models they use, how they are built, how they were evaluated, what you need in order to call them, and whether they are ready for production.**

> Status: concept. Nothing here has been built or tested. Names, scores, and prices are made-up examples.

![Owners and the platform fill in one record per agent, which people, client apps, other agents, security and finance read](images/one-record.svg)

## The idea in brief

- **Every agent is registered**, including private and experimental ones. Tools and skills are registered too.
- **Each record answers the same questions**, so a client can compare agents without contacting their owners.
- **It shows what is inside.** Each record lists the models used and summarizes the internal architecture.
- **Anyone who meets the conditions can call it.** Each agent publishes its own login and access rules, and the platform checks them on every call.
- **Each fact shows its source.** A score measured by the platform doesn't look the same as a claim typed in by the owner.
- **Production readiness is visible and searchable.** The platform grants it, not the owner.
- **Everything runs on Kubernetes.** The registry decides what is allowed, and agentgateway enforces it on every call inside the cluster.

The central rule is simple:

> **No record, no route.** An agent that isn't registered can't be reached.

This keeps the registry accurate. The platform depends on it, so it can't quietly become an outdated list.

## What the registry is not

| It is not | Because |
|---|---|
| A place that runs agents | Kubernetes runs them |
| In the path of each call | Agents keep working if the registry is down |
| A store for passwords or keys | It describes how to log in, but never holds secrets |
| A guarantee of quality | It shows evidence, and the client still judges the fit |

## Pages

| Page | What it covers |
|---|---|
| [1. The record](01-record.md) | What is stored for each agent, tool, and skill |
| [2. Stages and discovery](02-stages-and-discovery.md) | The production flag, visibility, and search |
| [3. Kubernetes design](03-kubernetes-design.md) | Components, agentgateway, and how the rules are enforced |
| [4. Building on agentregistry](04-building-on-agentregistry.md) | What the open-source project covers, and what we add |
| [5. From manifest to record](05-manifest.md) | The file a team writes, and how it becomes a registry record |

## Decisions so far

| # | Decision | Reason |
|---|---|---|
| 1 | Every agent must be registered | A partial list can't be trusted |
| 2 | Readiness is a stage on each version, with a simple production flag | One version can be live while the next is tested |
| 3 | The platform grants production | Owners shouldn't approve their own work |
| 4 | Agent-to-agent and agent-to-tool calls go through agentgateway inside the cluster | One place to check, limit, and record calls |
| 5 | Records live in a database, not in Kubernetes resources | They need search and history, and may span clusters |
| 6 | Access depends on published conditions, not on approving each client | Clients can start at once, and owners state their rules only once |
| 7 | The client combines answers from several agents | Agents stay independent of each other |
| 8 | Governance is a layer on top of agentregistry, subject to a trial | Its agent record has no fields for this, but its catalog is useful |

## Still open

1. **Several clusters:** is there one registry for all of them, or one for each that syncs to a central view? Starting point: one central registry, with a route controller in each cluster.
2. **Agents hosted elsewhere:** should agents in SaaS products be listed? Starting point: yes, marked *external*, and reached only through the gateway.
3. **Choosing agents at runtime:** may a client or agent pick a helper by itself? Starting point: only from production items whose conditions it meets.

How the end user is proven when one agent calls another is covered in the [Identity design](../identity/README.md).

Back to the [main concept](../README.md)
