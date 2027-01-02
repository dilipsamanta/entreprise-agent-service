# Identity

**How each agent knows who is calling, who they are acting for, and whether they meet its conditions.**

> Status: concept. Nothing here has been built or tested. Names and numbers are made-up examples.

## The problem

A customer asks the Support assistant, "Why was I charged twice?" To answer, the assistant calls two agents owned by other BUs: the Billing agent, and the Order lookup tool.

Neither of them meets the customer. Each hears only from the assistant. If they simply believed what it said, one tricked or faulty client could read anyone's bills and orders.

## The idea

![The Support assistant calls the Billing agent and Order lookup directly, with a separate pass for each](images/passes.svg)

Think of a **visitor pass** in an office building. It shows your name, who is escorting you, and the one floor you may visit, and it expires the same day. Going to another floor needs another pass.

Here, a pass is a short-lived signed token, and the client gets **a separate one for each agent it calls**.

- **Each agent sets its own conditions.** Anyone who meets them can get a pass and call it, with no request to the owner.
- **Two things are always proven:** which app or agent is calling, and which person it is acting for.
- **A pass works in one place only.** The pass for the Billing agent isn't accepted by Order lookup.
- **The agent that holds the data makes the final check.** It returns only what belongs to the customer named in the pass, whatever the client asked for.

## Three identities in every call

| Identity | In the example | Used to |
|---|---|---|
| **User** | Customer 84121 | Decide which data may be seen |
| **Caller** | Support assistant (`APP-1007`) | Check the agent's conditions, and charge the cost |
| **Provider** | Billing agent | Make sure the pass is used in the right place |

## Pages

| Page | What it covers |
|---|---|
| [1. Following one request](01-following-one-request.md) | How passes are issued and checked, and why we chose this approach |
| [2. Special cases](02-special-cases.md) | Agents calling agents, no user, employees helping customers, and long tasks |
| [3. Kubernetes design](03-kubernetes-design.md) | Certificates, the token service, agentgateway, and what to test |

## Decisions so far

| # | Decision | Reason |
|---|---|---|
| 1 | Each agent publishes its own conditions, and anyone who meets them can call it | Clients don't wait, and owners state their rules only once |
| 2 | The client calls each agent directly | Agents stay independent, and there is no chain to prove |
| 3 | Prove the calling app and the user separately | One can be valid when the other isn't |
| 4 | Issue a separate token for each agent | A token that works everywhere is too dangerous to pass around |
| 5 | The caller requests the token, using its own certificate | The token service then knows for certain who is asking |
| 6 | Tokens last about five minutes | Limits the damage if one is stolen |
| 7 | Agents without a user have their own narrow permissions | They must never borrow a person's access |
| 8 | Long tasks save a limited permission, not a token | A stored token can be stolen or misused |

## Still open

1. **Product or custom?** Can an existing identity product issue these tokens, or do we need a small token service of our own?
2. **Consent:** when must a customer be told, or asked, before another BU's agent sees their data?
3. **Other companies:** how would identity work if an agent outside the organization joins a request?

Back to the [main concept](../README.md)
