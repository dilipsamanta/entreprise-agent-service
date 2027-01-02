# 7. Roadmap and open decisions

[Home](../README.md) · Previous: [Architecture](06-architecture.md)

The plan is to prove that teams want this before building the full platform. Each phase must pass its test before the next one starts.

## Phases

### Phase 0: Find the use case

- Find one client problem that needs two BUs.
- Name the client team and both provider teams.
- Agree on data access, and record how long a direct integration would take.

**Move on when** all three teams commit people to a pilot.

### Phase 1: Prove the path

- Two providers and one client, using real requests in a controlled setting
- A simple registry, one gateway, single sign-on, tracing, and usage records
- Access conditions checked by the gateway, and a Helm template
- A trial of agentregistry and agentgateway against our needs

**Move on when** the client solves its problem, and we can trace and price every request.

### Phase 2: Make it self-service

- Publishing pipeline, platform-run evaluations, and self-service access conditions
- Budgets, spending limits, and cost reports without moving money
- A few more teams, including some that weren't involved in the design

**Move on when** a new team can publish or connect without help from the platform team, and costs match invoices within the agreed tolerance.

### Phase 3: Open to all BUs

- Chargeback through the existing process
- Combined agents that call other agents, where several clients need them
- "Proven in production" status, stronger sandboxing, and agreed support levels

There are no dates yet. They depend on the pilot teams and the size of the platform team.

## Main risks

| Risk | Early sign | Response |
|---|---|---|
| **Teams don't publish** | Few items after the pilot | Offer hosting, security checks, and cost recovery, and recognize teams whose items are reused |
| **The registry fills with stale items** | Items with no calls or no owner | Usage shown on listings, and automatic retirement |
| **We build too much too early** | Platform work without a client | Keep the phase tests strict |
| **Providers are swamped by support requests** | Slow responses | Publish support levels, and let owners limit clients |
| **Finance doesn't trust the numbers** | Unexplained gaps from invoices | Report only until they match |
| **Access conditions are too loose** | Unexpected callers or data use | Strict defaults, and a security review for sensitive items |
| **Access conditions are too strict** | Teams build workarounds | Show owners how many callers were refused, and why |
| **An open-source project stalls** | Few releases or maintainers | Rely on open protocols so parts can be replaced |

## Open decisions

| # | Decision | Suggested starting point | Who decides |
|---|---|---|---|
| 1 | Which cross-BU problem is the pilot? | One that needs two BUs, with low-risk data | BU leaders |
| 2 | Who owns and funds the platform? | Central funding during the pilot | Sponsor |
| 3 | How may customer data cross BUs? | End-user identity required on every call | Security, data owners |
| 4 | Who pays idle and shared costs? | Provider pays idle, center pays shared | Finance, BU leaders |
| 5 | What difference from invoices is acceptable? | Set after the reporting period | Finance |
| 6 | Are any BUs separate legal entities? | Confirm before chargeback | Finance, tax |
| 7 | What pass marks are needed for cross-BU use? | Platform-verified, with criteria set by risk | Marketplace council |
| 8 | How much notice before a version is retired? | 90 days | Marketplace council |
| 9 | Do we reuse agentregistry or build a registry? | Trial it in Phase 1 | Platform team |
| 10 | Do non-developers need to build agents? | Not in the first release | Sponsor |
| 11 | Which items need owner approval as a condition? | Only those that move money, change data, or expose very sensitive data | Security, provider teams |

## Next step

Decision 1 comes first, because every other choice is easier with a real problem in hand. A good candidate:

- needs knowledge or data from **two different BUs**
- has a client team that wants it solved **now**
- can start with **read-only** access
- has a result that is **easy to check** as right or wrong
