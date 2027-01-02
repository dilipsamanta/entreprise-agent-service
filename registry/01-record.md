# 1. The record

[Registry home](README.md) · Next: [Stages and discovery](02-stages-and-discovery.md)

This page describes what the **registry stores**. Teams don't write all of it. They write a shorter file, explained in [From manifest to record](05-manifest.md).

## Two levels: item and version

| Level | Holds | Changes when |
|---|---|---|
| **Item** (Billing agent) | Name, type, purpose, owner, visibility | Rarely |
| **Version** (1.4.0) | Interface, login needs, models, internal architecture, dependencies, evaluation, cost, stage | Every release |

This matters because a small prompt change can alter quality, cost, and behavior. Results from version 1.4.0 say nothing certain about 1.5.0.

A version is fixed once registered, and is tied to the exact container image by its digest. A tag such as `latest` can later point to something else.

## Three sources of facts

| Source | Meaning | Examples |
|---|---|---|
| **Declared** | The owner says so | Purpose, inputs and outputs, login needs, data used |
| **Measured** | The platform observed it | Evaluation results, cost, speed, errors |
| **Controlled** | The platform decided it | Stage, visibility, trust level |

The registry shows the source beside each fact. It also compares declared facts with reality. If an agent declares one tool but calls two, the record is flagged.

## What the record contains

| Section | Question it answers | Source |
|---|---|---|
| **Identity** | What is it, and which version? | Declared |
| **Purpose** | What is it for, and *not* for? | Declared |
| **Ownership** | Which BU and app own it (`buId`, `appId`), and who supports it? | App and support declared. BU looked up in the company directory |
| **Interface** | Which protocol, inputs, and outputs? | Declared, checked by the platform |
| **Authentication** | How do I prove who I am? | Declared, enforced by the gateway |
| **Authorization** | What do I need in order to call it? | Declared, enforced by the gateway |
| **Models** | Which models does it use, for what, and where do they run? | Declared, compared with real model calls |
| **Internal architecture** | How is it built, and what can it do by itself? | Declared, reviewed before production |
| **Dependencies** | Which tools, agents, and data sources does it use? | Declared, compared with real calls |
| **Data** | What kinds of data does it handle? | Declared, reviewed by security |
| **Evaluation** | What was tested, how, when, and with what result? | Criteria declared, results measured |
| **Cost and speed** | What does a typical call cost, and how long does it take? | Measured |
| **Stage and visibility** | Is it production-ready, and who can see it? | Controlled |

## Example record

This is what the registry holds after the platform has added its part. It is an illustration, not a final format.

```yaml
item:
  name: finance/billing-agent
  type: agent                       # agent, tool, or skill
  purpose: Explains charges, invoices, and payment status
  notFor: [Issuing refunds, Giving tax advice]
  owner:
    buId: BU-020                    # looked up from appId
    buName: Finance
    appId: APP-1042                 # must exist in the company directory
    appName: Billing app
    support: business-hours
  visibility: organization          # controlled

version:
  number: 1.4.0
  image: registry.example.com/billing-agent@sha256:<digest>
  stage: production                 # controlled
  production: true                  # derived from stage, for easy filtering

  interface:
    protocol: a2a
    address: http://agentgateway.internal/agents/finance/billing-agent

  authentication:
    caller: workload-identity       # which app or agent is calling
    endUser: required               # who it is acting for

  authorization:                    # anyone who meets all of this can call it
    callerStage: production
    callerBUs: any
    permissions: [billing.read]     # the end user must have these
    ownerApproval: not-needed
    callsPerMinute: 60              # for each calling app

  models:
    - name: example-large
      version: "2026-09"            # exact version, never "latest"
      provider: example-provider
      usedFor: [Gather facts, Explain]
      region: eu
      keepsOurData: false
    - name: example-small
      version: "2026-06"
      provider: example-provider
      usedFor: [Understand]
      region: eu
      keepsOurData: false

  architecture:
    pattern: single-agent           # or fixed-workflow, multi-agent
    framework: example-framework
    steps: [Understand, Gather facts, Explain, Check]
    canChangeData: false
    humanApproval: not-needed       # because it is read-only
    memory: none
    safetyChecks: [Customer match, Scope check]
    diagram: docs/architecture.svg

  dependencies:
    tools: []
    agents: []
    dataSources: [billing-records (read-only)]

  data: { classification: confidential, containsPersonalData: true }

  evaluation:
    trustLevel: platform-verified   # controlled
    testedOn: 2026-12-15
    testSet: { name: billing-questions, version: 3, cases: 200 }
    criteria:
      - { name: Correct answer, target: ">= 90%", result: "94%", passed: true }
      - { name: Wrong customer data shown, target: "0", result: "0", passed: true }
      - { name: High-end cost, target: "<= $0.30", result: "$0.25", passed: true }

  measured:
    costPerCall: { typical: 0.10, highEnd: 0.25, currency: USD }
    typicalSeconds: 4
```

## BU ID and App ID

Every item carries a `buId` and an `appId`. Names are for people to read, and IDs are for systems to use. A BU may be renamed, but its ID stays the same.

| Rule | Reason |
|---|---|
| **Use the IDs the organization already has** | A second numbering scheme would drift from finance and app inventories |
| **The owner gives only the `appId`** | The platform looks up the BU and names, so an app can't be listed under the wrong BU |
| **Both IDs are required at every stage** | Even an experiment needs an owner and a place to record its cost |
| **An unknown or closed `appId` is rejected** | Nothing can be registered without a real owner |
| **Only the owning app's team can register under its `appId`** | Stops one team from publishing, or charging costs, in another's name |

The same IDs appear in the registry, on Kubernetes workloads, and in usage records. This lets one search or report follow an agent from its owner to its cost.

**When an app moves to another BU,** its `appId` stays the same and its `buId` changes from that date. Past usage keeps the old `buId`, so closed months don't change. The agent's address should also keep working, even if it contains the old BU's name.

## Models

Clients and security need to know which models an agent relies on, because the model affects quality, cost, speed, and where data goes.

| Field | Why it matters |
|---|---|
| **Name and exact version** | Results from one model version don't carry over to another |
| **What it is used for** | An agent may use a small model for simple steps and a larger one for hard steps |
| **Provider and region** | Shows which company processes the data, and where. Looked up from the approved model list |
| **Data handling** | Whether the provider keeps the data or trains on it. Also looked up |
| **Backup model** | Used if the main model is unavailable, and must be evaluated too |

**The declaration is checked.** All model calls go through the model gateway, so the platform can compare the models declared with the models actually called. A mismatch flags the record.

**Changing a model creates a new version** of the agent, which must be evaluated again.

This also makes the registry useful when a model is retired or has a problem. One search answers "which production agents use this model?"

## Internal architecture

Two agents can have the same description but very different risks. One may only read data, while the other can issue refunds without asking anyone. A short summary of how the agent is built makes this visible.

![The Billing agent works in four steps, each showing its model, and uses only its own billing records](images/inside-an-agent.svg)

| Field | Question it answers |
|---|---|
| **Pattern** | Is it a fixed workflow, a single agent, or several agents working together? |
| **Main steps** | What happens between question and answer? |
| **Framework** | What is it built with? |
| **Ability to act** | Can it change data or contact people, or only read? |
| **Human approval** | Which actions need a person to agree? |
| **Memory** | What does it remember, for how long, and is it kept separate for each customer? |
| **Data sources** | Which databases and documents does it use? |
| **Safety checks** | What is checked before it answers or acts? |

### How much to show

| Level | Contents | Who sees it |
|---|---|---|
| **Summary** | The fields above and a simple diagram | Anyone who can see the agent |
| **Restricted detail** | Prompts, detailed safety rules, source code, internal addresses | The owner and security |

Prompts and detailed safety rules are restricted because they could help someone get around them. Hiding them is only an extra precaution, since the real protection comes from permissions and the gateway.

**Clients should read the architecture, but not build on it.** Their software should depend only on the interface, so the owner stays free to improve what's inside.

Models and tools can be checked against real calls. Other details, such as the main steps, can't be fully verified automatically, so they stay marked as declared and are reviewed before production.

## Authentication: describe, don't store

A record answers two separate login questions:

1. **Which app or agent is calling?** Each one has its own workload identity.
2. **Who is it acting for?** Some items require the end user's identity, and others don't.

| Item | Caller identity | End user | Reason |
|---|---|---|---|
| Billing agent | Required | Required | Shows one customer's private data |
| Public holiday lookup | Required | Not needed | Same answer for everyone |
| Nightly invoice checker | Required | None exists | Runs on a schedule with its own narrow permissions and a named human owner |

Keys, passwords, and tokens never go into the registry. The [Identity design](../identity/README.md) explains how both identities are proven on each call.

## Authorization: publish the conditions

The owner states once what a caller needs. **Anyone who meets every condition can call the agent**, without asking first.

| Condition | Meaning |
|---|---|
| `callerStage` | The calling app or agent must be at this stage |
| `callerBUs` | Any BU, or a list of BU IDs |
| `permissions` | What the end user must be allowed to do |
| `ownerApproval` | `not-needed` for most items, `required` for the most sensitive |
| `callsPerMinute` | The limit for each calling app |

Client apps need a short registry entry too, with their `appId` and stage, so the platform can check them.

A client team can compare the conditions with its own app before writing any code. The registry can also do it for them, and list every item their app is able to call.

Conditions decide who may **call** the agent. They don't decide what data comes back: the agent still returns only what the end user is allowed to see.

An agent that calls other agents must have conditions at least as strict as theirs. Otherwise a caller could use it to reach something it can't call directly.

## Evaluation: enough detail to judge

A score alone is misleading, because "94%" on ten easy questions means little. Each result therefore shows the criteria, target, number of cases, test date, test set version, and who ran it. If a test set is confidential, the record gives a summary of what it covers.

An evaluation becomes **out of date** when it is older than an agreed limit, or when the model behind the agent changes. The record shows this, and the platform runs the tests again.

## Tools and skills

Tools and skills use the same record, with a few differences:

| Section | Tool | Skill |
|---|---|---|
| **Interface** | MCP | Downloaded package, with no address |
| **Authentication** | Same as an agent | Permission to download |
| **Models** | Usually none | Models it was tested with |
| **Internal architecture** | Data sources, and whether it can change data | Files and scripts it contains |
| **Evaluation** | Correct results, errors, speed | Improvement with the skill compared with without it |
| **Cost** | Per call | Extra model usage in the client's own agent |

## Using existing standards

We shouldn't invent a format for what standards already describe.

- **Agents:** the [A2A Agent Card](https://a2a-protocol.org/latest/specification/) covers name, version, address, skills, and login methods. It also allows extensions and signatures.
- **Tools:** the MCP registry's [`server.json`](https://github.com/modelcontextprotocol/registry/blob/main/docs/reference/server-json/generic-server-json.md) covers name, version, and connection details, and has a `_meta` field for custom data.

The registry imports those descriptions and adds ownership, models, internal architecture, evaluation, cost, stage, and visibility. Its own record remains the authority, since an Agent Card is written by the agent's owner.
