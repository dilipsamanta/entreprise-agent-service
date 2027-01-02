# 5. From manifest to record

[Registry home](README.md) · Previous: [Building on agentregistry](04-building-on-agentregistry.md)

An agent is described in two places, and they are easy to confuse:

- The **manifest** is a short file the **team writes**. Think of it as an application form.
- The **record** is the full entry the **registry stores**. It holds the form, plus everything the platform checked, measured, and decided.

![The team writes a manifest, the platform checks it and creates a record, and the record becomes a route on agentgateway](images/manifest-to-record.svg)

## Step by step

1. **The team writes the manifest** and keeps it in Git, next to the agent's code.
2. **The team publishes a version.** Its build pipeline builds the container image and sends it to the platform with the manifest.
3. **The platform checks both.** If something fails, the team gets a report explaining what to fix.
4. **The registry creates the record** and adds what it looked up, measured, or decided.
5. **The agent is deployed,** and the controller creates its agentgateway route. Anyone who meets its conditions can now call it.

An experiment goes through only the basic checks in step 3. The tests become mandatory before production.

## The smallest manifest

This is enough to register an experiment:

```yaml
type: agent
name: billing-agent
version: 0.1.0
appId: APP-1042
purpose: Explains charges, invoices, and payment status

authentication:
  endUser: required

authorization:
  permissions: [billing.read]

data:
  classification: confidential
  containsPersonalData: true

models:
  - { name: example-large, version: "2026-09" }

architecture:
  canChangeData: false
```

## The full manifest

A version heading for production needs more detail:

```yaml
type: agent
name: billing-agent
version: 1.4.0
appId: APP-1042
support: business-hours

purpose: Explains charges, invoices, and payment status
notFor: [Issuing refunds, Giving tax advice]

interface:
  protocol: a2a
  input: schemas/question.json
  output: schemas/answer.json

authentication:
  endUser: required

authorization:
  callerStage: production
  callerBUs: any
  permissions: [billing.read]
  ownerApproval: not-needed
  callsPerMinute: 60

data:
  classification: confidential
  containsPersonalData: true

models:
  - { name: example-large, version: "2026-09", usedFor: [Gather facts, Explain] }
  - { name: example-small, version: "2026-06", usedFor: [Understand] }

architecture:
  pattern: single-agent
  framework: example-framework
  steps: [Understand, Gather facts, Explain, Check]
  canChangeData: false
  humanApproval: not-needed
  memory: none
  safetyChecks: [Customer match, Scope check]
  diagram: docs/architecture.svg

dependencies:
  tools: []
  agents: []
  dataSources: [billing-records (read-only)]

evaluation:
  testSet: tests/billing-questions.jsonl
  criteria:
    - { name: Correct answer, target: ">= 90%" }
    - { name: Wrong customer data shown, target: "0" }
    - { name: High-end cost, target: "<= $0.30" }

operations:
  rollbackTo: 1.3.2
```

## What each part means

| Part | In plain words |
|---|---|
| `type`, `name`, `version` | What this is, and which release |
| `appId` | The app that owns it and receives its costs |
| `support` | When someone is available to help |
| `purpose`, `notFor` | What to use it for, and what not to |
| `interface` | How to call it, what to send, and what comes back |
| `authentication` | Whether it needs to know who the end user is |
| `authorization` | What a caller needs. Anyone who meets every condition can call it |
| `data` | How sensitive the information is |
| `models` | Which AI models it uses, and for what |
| `architecture` | How it is built, and whether it can change anything |
| `dependencies` | The data it relies on, and any tools or agents it calls. Most agents call none |
| `evaluation` | How to test it, and what counts as a pass |
| `operations` | Which version to return to if this one goes wrong |

Every caller must prove which app or agent it is, so the manifest doesn't need to ask for that.

## What the team can't write

These values are added by the platform. A manifest that tries to set them is rejected.

| Value | Where it comes from |
|---|---|
| `buId`, and the BU and app names | Looked up from `appId` in the company directory |
| Model provider, region, and data handling | Looked up in the list of approved models |
| Image digest | The build pipeline |
| Evaluation results and trust level | Tests run by the platform |
| Cost and speed | Measured during tests, then from real calls |
| Stage and production flag | Requested by the owner, granted by the platform |
| Visibility | Starts as private. The owner requests a change. |
| Gateway address | Created by the platform |

This is why a client can trust the record more than the manifest alone: **nobody can give their own agent a 94% score or mark it as production-ready.**

## Three files, three purposes

The design pages show three kinds of YAML:

| | Manifest | Record | Kubernetes resources |
|---|---|---|---|
| **Describes** | The agent, in the team's words | The agent, as the platform knows it | How to run and reach it |
| **Written by** | The team | The platform | The platform |
| **Stored in** | The team's Git repository | The registry database | The cluster |
| **Example** | This page | [The record](01-record.md#example-record) | [From record to route](03-kubernetes-design.md#from-record-to-route) |

Teams write only the first one.

## Why a file instead of a web form?

- **It stays with the code,** so every version has a matching description.
- **Changes are reviewed and tracked** like any other code change.
- **Publishing can be automated,** with nobody retyping details.

Teams that prefer a form could use one that creates this file for them.

## When something changes

| Change | What the team does |
|---|---|
| Code, prompt, model, or tool | Updates the manifest and publishes a new version |
| Tests or pass marks | Publishes a new version, so results always match their tests |
| Move to production, or wider visibility | Sends a request to the registry, with no new version |
| Access conditions | Updates the manifest, with no new version. Stricter conditions need notice to clients |
| Purpose wording or support hours | Updates the manifest. The item's details change, with no new version |

## Tools and skills

They use the same file with fewer parts. A tool sets `type: tool` and `protocol: mcp`, and usually has no models. A skill sets `type: skill` and has no `interface`, because clients download it instead of calling it.

The field names here are a proposal. Once they settle, the platform should publish a schema, so that editors and build pipelines can catch mistakes before a team publishes.
