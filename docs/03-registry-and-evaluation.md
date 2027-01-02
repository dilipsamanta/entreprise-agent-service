# 3. Registry and evaluation

[Home](../README.md) · Previous: [How it works](02-how-it-works.md) · Next: [Cost and chargeback](04-cost-and-chargeback.md)

The registry is where one team decides whether to depend on another team's work. A name and description aren't enough for that.

This page is an overview. The [Registry design](../registry/README.md) goes deeper.

## What every listing shows

| Section | Contents |
|---|---|
| **Purpose** | What it does, example requests, and what it does *not* do |
| **Owner** | BU, app, contact, and support level |
| **Interface** | Inputs, outputs, and errors |
| **Access conditions** | How callers prove who they are, and what they need in order to call it |
| **Quality** | Evaluation criteria, results, trust level, and test date |
| **Cost** | Typical and high-end cost per call, including calls it makes to others |
| **Performance** | Response time and availability |
| **Data** | Types of data used and where they are processed |
| **Dependencies** | Models, tools, and other agents it relies on |
| **Version** | Current version, change history, and retirement date if any |

Measured values, such as cost and response time, come from the platform rather than being typed in. This keeps listings from going out of date.

## The publishing journey

![Submit, validate, scan, evaluate, list, and monitor, followed by three trust levels](images/publishing.svg)

A version never changes after it is listed. Changing the prompt, model, tools, or code creates a new version that goes through the same steps, because any of them can change behavior.

## Example manifest

Each team describes its item in a small file kept with its code. The platform checks it, then adds what the team can't write itself, such as test results, cost, and the production flag. This is a shortened example:

```yaml
type: agent
name: billing-agent
version: 1.4.0
appId: APP-1042               # the platform looks up the BU and cost center
purpose: Explains charges, invoices, and payment status
interface:
  protocol: a2a
authentication:
  endUser: required
authorization:              # anyone who meets this can call it
  callerStage: production
  permissions: [billing.read]
models:
  - { name: example-large, version: "2026-09" }
architecture:
  canChangeData: false
dependencies:
  dataSources: [billing-records (read-only)]
evaluation:
  testSet: tests/billing-questions.jsonl
  criteria:
    - { name: Correct answer, target: ">= 90%" }
```

[From manifest to record](../registry/05-manifest.md) explains every part.

## Making evaluation trustworthy

Provider teams supply a **test set**, the **criteria**, and the **pass marks**. The platform then runs the tests and attaches the results to that exact version.

### What to test

| Item | Main measures |
|---|---|
| **Agent** | Task success, safety, refusing out-of-scope requests, cost, response time |
| **Tool** | Correct results, error handling, availability, response time |
| **Skill** | How much an agent improves with the skill compared with without it |

### Three trust levels

| Level | Meaning | Suggested use |
|---|---|---|
| **Self-declared** | The owner's own claim | Experiments only |
| **Platform-verified** | The platform ran the owner's tests and they passed | Minimum for use by another BU |
| **Proven in production** | Meets its targets with real clients over an agreed period | Important customer-facing work |

### What a score does and doesn't tell you

A pass means the item met *the owner's* tests. Those tests may be too easy, or may not resemble the client's situation. Four safeguards help:

- Listings show the criteria, the number of test cases, and the date, not just a score.
- **Clients can run their own test cases** before requesting access.
- Clients can report failures, which owners add to the test set.
- Tests run again on a schedule and whenever the underlying model changes.

Agents can give different answers to the same question, so agent tests should run several times and report the range. When an AI model is used to grade answers, people should check a sample of its grading.

Test sets that contain sensitive information should be anonymized. If they can't be shared, the listing shows a summary instead.

## Changes and retirement

- Clients choose a version, and are told when a new one is available.
- New versions can be tried on a small share of traffic first.
- Owners must give notice before retiring a version. The notice period is an [open decision](07-roadmap-and-decisions.md#open-decisions).
- An item without an active owner is flagged, closed to new clients, and then retired.
