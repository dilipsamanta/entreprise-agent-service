# 4. Cost and chargeback

[Home](../README.md) · Previous: [Registry and evaluation](03-registry-and-evaluation.md) · Next: [Security and governance](05-security-and-governance.md)

BUs are already charged for shared services. The marketplace doesn't need its own billing system. It supplies accurate usage records to the existing process.

## When clients see cost

| When | What they see |
|---|---|
| **Before** | Typical and high-end cost per call, shown in the registry |
| **During** | A spending limit per call or task, and the actual cost returned with the result |
| **After** | Monthly spend by app, BU, provider, and item |

## Following one request

![A $0.12 request broken down into a receipt and a settlement between three BUs](images/cost.svg)

**The app that makes the call pays for it.** The Support assistant called two items, so its receipt has both, with a breakdown.

The gateway identifies the caller and records the usage of each call, so no agent reports its own cost. A shared tracking ID links calls that belong to the same customer request.

If a client calls an agent that itself calls others, the same rule applies all the way down: **the app that started the request pays**, and the receipt shows each part. The price listed for such an agent includes the calls it makes.

## Avoiding double charging

This is the most important point for finance. The existing process most likely bills the BU that *owns* a resource. In the example, Finance and Retail have already paid $0.10 and $0.02 for running their items. Simply charging Customer Care another $0.12 would count the same cost twice.

Each charge to a client therefore needs a matching credit to the provider:

| BU | Already paid | Adjustment | Final cost |
|---|---:|---:|---:|
| Customer Care (client) | $0.00 | +$0.12 | **$0.12** |
| Finance (provider) | $0.10 | −$0.10 | **$0.00** |
| Retail (provider) | $0.02 | −$0.02 | **$0.00** |
| **Organization** | **$0.12** | **$0.00** | **$0.12** |

Adjustments must always add up to zero, which gives finance a simple monthly check.

If model usage is billed to one central account instead, that part can be charged straight to the client with no provider credit.

## What is included

| Cost | How it is calculated | Who pays (proposed) |
|---|---|---|
| Model usage | Measured per call | Client |
| Compute while serving a call | Estimated share based on usage | Client |
| Paid external services | Measured per call where possible | Client |
| Calls an agent makes to others | Added from each item's own record | Client |
| Idle capacity | Total cost minus the share used by calls | Provider |
| Shared platform (registry, gateway, test runs) | Total platform cost | Central funding at first |
| Skills | Part of the client's own model usage | Client, already in its own costs |

Leaving idle cost with the provider encourages teams to scale down when nobody is calling.

## Failed calls

| Situation | Proposed rule |
|---|---|
| Rejected by the gateway | No charge |
| Provider or platform error | Provider bears the cost |
| Completed, but the answer wasn't useful | Client pays |
| Stopped at the client's spending limit | Client pays for usage up to that point |

"Not useful" is hard to judge call by call. Instead, the registry shows **cost per successful task**, so inefficient items stand out.

## Budgets

- Each client app sets a monthly budget for each item it uses, with alerts before the limit.
- A BU can set an overall ceiling across its apps.
- When a budget runs out, new calls stop unless the BU has chosen to receive warnings only.
- If an agent calls others, the limit covers all of those calls too.

A running call can slightly exceed its limit, because some costs are only known once a step finishes.

## Moving toward chargeback

1. **Report only, for one or two months.** Publish the numbers, compare them with real invoices, and move no money.
2. **Agree on the rules.** Settle the acceptable difference from invoices, who absorbs it, and how disputes work.
3. **Charge at actual cost.** Send monthly totals to the existing process, and keep call-level detail for disputes.

Fixed prices could come later. They are easier for clients to budget, but the provider takes the risk of expensive requests. Markup isn't proposed. If BUs are separate legal entities, finance and tax specialists should review any cross-BU charges first.
