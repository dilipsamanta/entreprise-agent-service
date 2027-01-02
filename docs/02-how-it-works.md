# 2. How it works

[Home](../README.md) · Previous: [Why build this](01-why.md) · Next: [Registry and evaluation](03-registry-and-evaluation.md)

## Agents, tools, and skills

Teams can publish three kinds of items.

| | Agent | Tool | Skill |
|---|---|---|---|
| **What it is** | Works out how to complete a task | Performs one defined action | Instructions and files that teach an agent how to do something |
| **Everyday comparison** | A specialist you hand a problem to | A calculator | A how-to guide |
| **Example** | Billing agent explains a charge | Order lookup returns an order | Refund policy explains the rules |
| **How it is used** | Called through the gateway | Called through the gateway | Downloaded into the client's own agent |
| **Who runs it** | The provider | The provider | The client |
| **Cost per use** | Varies with the task | Usually small and steady | Part of the client's own model usage |

**Choosing between them:** if the steps are always the same, publish a tool. If the work needs judgment across several steps, publish an agent. If another agent only needs your knowledge or method, publish a skill.

## Organization, BU, and App

The marketplace follows the structure we already have.

![The organization contains BUs, BUs contain apps, and apps own or call published items](images/hierarchy.svg)

The **App** is the basic unit:

- Every app has its own identity and is linked to an existing cost center.
- Every published item is owned by one app.
- Every call records the app that started it and the app that served it.
- Costs, budgets, and reports roll up from App to BU to Organization.

One app can be both a client and a provider. For example, the Billing app could publish its agent and also call another BU's tool.

## Worked example: "Why was I charged twice?"

**Setting up, once**

1. Finance publishes its *Billing agent*, and Retail publishes its *Order lookup* tool. Each one lists the conditions for calling it, and the platform verifies both.
2. The Customer Care team finds them in the registry, and reviews their test results, cost, and conditions.
3. Its Support assistant meets the conditions of both, so the team can start building. It sets a monthly budget for each one.

**Answering a customer**

1. A customer asks the *Support assistant* about a duplicate charge.
2. The assistant calls the **Billing agent**, which reports two charges, one of them a temporary hold that will be released.
3. The assistant calls **Order lookup**, which reports that the customer placed only one order.
4. The assistant combines the two answers: "You placed one order. The second charge is a temporary hold and will be released."
5. Both calls are recorded against the Support assistant: $0.10 for billing and $0.02 for the order, $0.12 in total.

Both calls go through the gateway, and each provider shows only this customer's data. The Billing agent and Order lookup never talk to each other, and don't need to know that the other exists.

[Cost and chargeback](04-cost-and-chargeback.md) follows that $0.12 step by step.

## Who combines the answers?

**The client does.** It knows its customer, the question, and how to present the answer. Each agent covers its own domain and nothing more.

| | Client combines the answers (default) | An agent calls other agents (exception) |
|---|---|---|
| **Links between BUs** | None between providers | One provider depends on another |
| **Data** | Each provider sees only its own | Another BU's data passes through an agent |
| **Cost** | Client pays each provider directly | Costs are nested |
| **Failures** | The client sees which call failed | Hidden inside another agent |
| **Good for** | Most cases | The same combination needed by many clients |

If several clients keep building the same combination, one team can publish it as an agent of its own, such as a *Dispute agent*. It then follows the same rules as any other caller.

## Long-running work

Some tasks take minutes or wait for a person to approve something. For these, the client submits the task, receives a task ID, and can then follow progress, respond to questions, or cancel. This needs to be supported from the start, because adding it later would change every client.
