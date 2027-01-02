# 4. Building on agentregistry

[Registry home](README.md) · Previous: [Kubernetes design](03-kubernetes-design.md) · Next: [From manifest to record](05-manifest.md)

[agentregistry](https://github.com/agentregistry-dev/agentregistry) is an open-source registry for agents, MCP servers, skills, and prompts. It runs on Kubernetes and is close to what we want. This page compares it with our concept, based on its documentation and API definition rather than hands-on use.

## What it covers

| Our need | In agentregistry? | Notes |
|---|:---:|---|
| Catalog of agents, tools, and skills | Yes | Also prompts, plugins, and models |
| Versions | Yes | Uses tags |
| Links from agents to tools and skills | Yes | |
| Database storage | Yes | PostgreSQL |
| Deployment to Kubernetes | Yes | Through kagent |
| Working with agentgateway | Partly | Its README says it sets up routes for MCP servers. We didn't confirm this for agents. |
| Labels for filtering | Yes | Simple text values only |
| BU and app ownership | Partly | No owner field, but `buId` and `appId` could be stored as labels and used as filters |
| Models used | Partly | It has a separate model record. The model fields on the agent record are marked as deprecated. |
| Internal architecture | No | Links to tools and skills only |
| Login requirements | Not found | Handled at the gateway |
| Evaluation results | Not found | |
| Production stage | Not found | |
| Visibility and access conditions | Not found | The README mentions approval, but the parts of the API we read have no fields for it |
| Cost | Not found | |

"Not found" means that it wasn't in the pages we read. It may exist elsewhere, including in the commercial version from Solo.io.

## Why we can't just add fields

The API definition rejects unknown fields on an agent record. Labels and annotations are allowed, but they hold only simple text. That suits `bu=finance` or `stage=production`. It doesn't suit an evaluation with criteria, results, and history.

Labels are also a weak place for the production flag. Anyone who can edit the record might be able to change them.

## Options

| Option | Advantage | Drawback |
|---|---|---|
| **A. Use labels only** | Quick to try | No real evaluation, access conditions, or trusted production flag |
| **B. Change agentregistry's code** | One system | We must maintain our own copy as the project changes |
| **C. Add a governance layer on top** | Keeps the project unchanged, and our rules stay ours | Two sets of data to keep in step |
| **D. Build our own registry** | Exact fit | More to build and maintain |
| **E. Use a cloud provider's registry** | Managed for us | Ties the design to one cloud, and may not fit the BU model |

## Recommendation: option C, after a short trial

```
   People, client apps, agents
              │
              ▼
┌──────────────────────────────────┐
│  Registry page and API (ours)    │   one place to look
├────────────────┬─────────────────┤
│  agentregistry │ Governance      │
│                │ layer (ours)    │
│  what exists,  │ owner, stage,   │
│  versions,     │ visibility,     │
│  links         │ evaluation,     │
│                │ models, design, │
│                │ login, cost     │
└────────────────┴─────────────────┘
              │
              ▼
   Route controller → agentgateway
```

Users see one registry. Behind it, each record joins the two parts using its name and version.

Three rules keep them in step:

1. All registration goes through our API, which writes to both parts.
2. Our layer has the final say. An item without a governance record isn't shown and gets no route.
3. Image digests are stored on our side, because a tag might later point to a different image.

## The honest question

Our layer holds most of what makes this registry different. If agentregistry ends up as only a list of names and versions, then keeping two systems in step may cost more than it saves, and **option D becomes the better choice**.

The trial should answer:

- Does it save real work in packaging, deployment, or discovery?
- Can its own routing be turned off, so that only our controller creates routes?
- Can direct access to its API be blocked, so nobody bypasses our rules?
- Can we deploy without kagent, or are we willing to depend on it?
- How often do its API and database change between versions?

One compatibility point to watch: its documentation says it supports kagent 0.10.x, and that kagent 1.0.0 and newer are incompatible.

Whichever option wins, clients should depend on **our API** and on the open A2A and MCP standards. The part behind the API can then be replaced without affecting them.

## Sources

Read on 31 December 2026: [README](https://raw.githubusercontent.com/agentregistry-dev/agentregistry/main/README.md), [concepts](https://aregistry.ai/docs/about/concepts/), [architecture](https://aregistry.ai/docs/about/architecture/), [deploying with kagent](https://aregistry.ai/docs/agents/deploy/kagent/), [API definition](https://raw.githubusercontent.com/agentregistry-dev/agentregistry/main/openapi.yaml) (read in part). We couldn't confirm the current release number.
