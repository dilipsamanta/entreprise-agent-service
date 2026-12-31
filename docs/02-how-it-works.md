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

One app can be both a client and a provider. In the diagram, the Billing app's agent serves Customer Care and also calls a Retail tool.

## Worked example: "Why was I charged twice?"

**Setting up, once**

1. Finance publishes its *Billing agent*, and Retail publishes its *Order lookup* tool. The platform verifies both.
2. Retail approves the Billing app to use Order lookup.
3. The Customer Care team finds the Billing agent, reviews its test results and cost, and runs a few of its own questions against it.
4. The team requests access, stating the purpose, the data involved, and a monthly budget. Finance approves.

**Answering a customer**

1. A customer asks the *Support assistant* about a duplicate charge.
2. The assistant calls the Billing agent through the gateway. The gateway confirms the app's identity, approval, and budget.
3. The Billing agent finds two charges and needs the order details, so it calls Order lookup, also through the gateway.
4. Order lookup checks that this request may see this customer's order, then returns it.
5. The Billing agent explains that one charge is a temporary hold that will be released.
6. The assistant replies to the customer. The $0.12 cost is recorded against the Support assistant.

[Cost and chargeback](04-cost-and-chargeback.md) follows that $0.12 step by step.

## Long-running work

Some tasks take minutes or wait for a person to approve something. For these, the client submits the task, receives a task ID, and can then follow progress, respond to questions, or cancel. This needs to be supported from the start, because adding it later would change every client.
