# Enterprise Agent Marketplace

**One place where any team can publish an AI agent, tool, or skill, and any other team can find it, trust it, use it, and see what it costs.**

> Status: concept for discussion, December 2026. Nothing has been built yet. The BU names, apps, and prices in these pages are made-up examples.

![Provider teams publish to a registry, client teams discover and call through a gateway, and usage flows into a monthly statement](docs/images/concept.svg)

## The idea in six steps

1. **Publish.** A team submits an agent, tool, or skill from its own domain, along with the tests that show it works.
2. **Verify.** The platform runs those tests itself before listing the item.
3. **Discover.** Another team searches the registry, compares quality and cost, and checks the conditions for using each item.
4. **Call.** The client app calls the agent or tool through one gateway, which checks identity, the owner's conditions, and budget. Anyone who meets the conditions can call it.
5. **Route.** The gateway sends the call to the owning team's agent or tool.
6. **Account.** Usage and cost are recorded for each app and BU, then sent to the chargeback process we already have.

Skills work slightly differently: a client downloads a skill and runs it inside its own agent, so steps 4 to 6 don't apply. See [How it works](docs/02-how-it-works.md#agents-tools-and-skills).

## Why it matters

Our BUs work in different domains and serve different customers. As each one builds agents, others can't easily tell what exists, whether it's reliable, or what it would cost to use. The marketplace answers those questions in one place.

Hosting agents is not the hard part. The value is in **verified quality** and **transparent cost**, which let one BU depend on another.

## What we need from leaders

| Who | Decision |
|---|---|
| **BU leaders** | Name one client team and two provider teams from different BUs for a pilot |
| **Finance** | Agree to one or two months of cost reporting before any money moves between BUs |
| **Security** | Agree how customer data may cross BU boundaries |
| **Platform sponsor** | Fund the shared platform centrally during the pilot |

The full list is in [Roadmap and open decisions](docs/07-roadmap-and-decisions.md#open-decisions).

## Read more

| Page | What it covers | Most useful for |
|---|---|---|
| [1. Why build this](docs/01-why.md) | The problem, who benefits, and what is out of scope | Everyone |
| [2. How it works](docs/02-how-it-works.md) | Item types, the Org → BU → App model, and a worked example | Everyone |
| [3. Registry and evaluation](docs/03-registry-and-evaluation.md) | What teams publish and how quality is verified | Provider and client teams |
| [4. Cost and chargeback](docs/04-cost-and-chargeback.md) | How each call is priced, charged, and settled | Finance, BU leaders |
| [5. Security and governance](docs/05-security-and-governance.md) | Access, customer data, and ownership | Security, risk |
| [6. Architecture](docs/06-architecture.md) | Kubernetes design and build-or-reuse choices | Engineers |
| [7. Roadmap and open decisions](docs/07-roadmap-and-decisions.md) | Phases, risks, and what is undecided | Sponsors, everyone |

## Detailed designs

| Folder | What it covers |
|---|---|
| [Registry](registry/README.md) | The single store for all agents: records, production stages, discovery, and Kubernetes design |
| [Identity](identity/README.md) | How agents and tools know who is really asking, across several calls |
