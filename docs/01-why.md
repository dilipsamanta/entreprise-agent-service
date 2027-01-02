# 1. Why build this

[Home](../README.md) · Next: [How it works](02-how-it-works.md)

## The problem

Each BU knows its own domain best. Finance understands billing, and Retail understands orders. But customers' questions often cross those lines:

> "Why was I charged twice for my order?"

Answering this takes billing knowledge *and* order knowledge. Without a shared platform, the Customer Care team has to find the right people in two BUs, agree on access, build two integrations, and hope both keep working. The next team then does it all again.

Four questions have no easy answer today:

| Question | What the marketplace provides |
|---|---|
| What already exists? | One searchable registry across all BUs |
| Can I rely on it? | Test results produced by the platform, not only by the owner |
| Am I allowed to use it? | Conditions published by the owner, which a team can check for itself |
| What will it cost me? | An expected cost before use and the actual cost after |

These problems are our working assumption. The pilot should confirm them with real teams.

## Who benefits

- **Provider teams** get hosting, security checks, monitoring, and cost recovery. They also get visible proof that others use their work.
- **Client teams** build on working capabilities instead of rebuilding another BU's domain knowledge.
- **BU leaders** see what their apps spend and what their teams contribute.
- **Security and risk** get one place to control and audit agent activity.
- **Finance** gets usage records that fit the existing chargeback process.

## Principles

1. **Domains own their items.** The platform team runs the marketplace. It doesn't own the billing agent.
2. **Visible does not mean callable.** Everyone can browse, but only callers who meet an item's published conditions can use it.
3. **Evidence over claims.** Quality scores come from tests that the platform runs.
4. **No surprise costs.** Clients see an expected cost first, and can set a limit.
5. **Each agent stands alone.** It covers its own domain, and the client combines the answers.
6. **Use the simplest thing that works.** A lookup should be a tool, not an agent.
7. **Any framework is welcome.** Teams follow a shared contract, not a shared coding framework.

## Out of scope for now

- A no-code agent builder for non-developers
- Selling agents outside the organization
- Provider markup or profit between BUs
- Agents freely choosing and calling any other agent

## How we will know it works

| Measure | Why it matters |
|---|---|
| Items used by at least one *other* BU | Shows real sharing, not just publishing |
| Time from finding an item to a first successful call | Shows whether it beats direct integration |
| Share of items with platform-verified tests | Shows whether trust is real |
| Cost per successful task | Shows value, not just volume |
| Difference between metered cost and invoices | Shows whether finance can rely on the numbers |

Targets should be set after the pilot gives us a baseline.
