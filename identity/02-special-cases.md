# 2. Special cases

[Identity home](README.md) · Previous: [Following one request](01-following-one-request.md) · Next: [Kubernetes design](03-kubernetes-design.md)

## When an agent calls another agent

Normally the client calls each agent itself. But suppose several clients keep combining billing and order information in the same way. One team could publish a **Dispute agent** that does it for them. The client then calls only the Dispute agent, which calls the other two.

The same rule applies: **to the Billing agent, the Dispute agent is just another caller that must meet its conditions.** Three things are added:

| Addition | Reason |
|---|---|
| The Dispute agent exchanges the pass it received for a new one, still naming the customer | The Billing agent still knows who is really asking |
| The new pass lists both the Dispute agent and the client before it | Audit can show the whole path |
| The new pass includes `origin_app_id`, the app that started the request | That app pays for every call |

- **Permissions can shrink, but never grow.** The client's pass to the Dispute agent must already include reading bills and orders, or the Dispute agent can't get passes for them.
- **Its conditions must be at least as strict as those of the agents it calls.** Otherwise a client could use the Dispute agent to get around the Billing agent's conditions. The registry can compare them when the agent is published.
- **Only the current carrier counts for access.** The standard for these tokens (RFC 8693) says that earlier carriers in the chain are for information only. We use them for audit and cost.

This is more complex than direct calls, which is another reason to keep it as the exception.

## Agents with no user

A nightly agent that checks invoices isn't acting for anyone. No person has logged in.

| Rule | Reason |
|---|---|
| It uses its own identity, with permissions set for that job | It must never borrow a person's access |
| It gets the minimum, such as "read invoices changed today" | It can often see many customers, so mistakes affect more people |
| A named person is responsible for it | Someone must answer for what it does |
| Its registry record says that it runs without a user | Reviewers and providers can see this |
| Providers must allow calls without a user in their conditions | Otherwise, leaving out the user would be a way around the checks |

The last rule matters most. If a pass is missing its user, a provider that expects one must **refuse the call**, and not treat it as an internal request.

## An employee helping a customer

A call center employee uses the Support assistant on behalf of a customer who is on the phone. Two people are now involved, and the pass must not confuse them.

| | Customer uses it directly | Employee helps a customer |
|---|---|---|
| **Person asking** | Customer 84121 | Employee 5530 |
| **Customer concerned** | Customer 84121 | Customer 84121 |
| **Access depends on** | The customer's own rights | The employee's role, *and* an open case for this customer |
| **Audit shows** | The customer | The employee and the customer |

The pass names the employee as the user, and the customer as a separate field. The token service adds that customer only after the case system confirms that the employee is handling the case. Without this, an employee could look up anyone by typing in a customer number.

## Long tasks

![The platform saves a limited permission while waiting for approval, checks again, and then issues a new pass](images/long-task.svg)

Some tasks take longer than a token lasts. Making tokens last for days would be risky, so the platform saves a **limited permission for that one task** instead.

It records:

- who asked, and for which customer
- exactly what may be done, with a limit such as $40
- which agent may do it
- when the permission ends

When the task resumes, the platform checks everything again. Is the customer's account still active? Does the caller still meet the conditions? Has the amount changed? Only then does it issue a new five-minute pass.

**Approval is recorded separately from the request:**

- The approver uses their own login, and approves the specific action shown to them.
- If the amount or action changes, approval is needed again.
- The person who asked can't approve their own request.
- An agent can prepare an approval request, but can never approve it.

The customer should be able to see and cancel waiting tasks.

## Different customer IDs in different BUs

Customer 84121 in Finance may be customer R-20977 in Retail. If each BU uses its own IDs, the Support assistant can't use the same ID for both agents.

| Option | When it fits |
|---|---|
| **One customer ID across the organization** | Best, if it already exists |
| **The token service translates IDs** | BUs have different IDs, and a trusted matching list exists |
| **The provider translates IDs** | Only one or two providers need it |

An agent must never do the matching, for example by searching for a similar name. A wrong match would show one customer another customer's data.

If a customer can't be matched with certainty, the call should stop and say so.

## Clients outside the cluster

Apps outside Kubernetes don't have a cluster certificate. They identify themselves to the outside gateway using a method the organization already trusts, such as a signed client credential. After that, they get passes in the same way as any other app.

Outside clients can reach only items that are marked for outside use.

## Skills

A skill runs inside the client's own agent, so it has no identity of its own. It can do whatever that agent can do. This is why skills must be reviewed like code before an agent loads them.

## Withdrawing access

| Need | What happens | Takes effect |
|---|---|---|
| Customer logs out | No new passes are issued from that login | Existing passes expire within about five minutes |
| A caller no longer meets the conditions | The token service stops issuing passes | Existing passes expire within about five minutes |
| An owner or security blocks a caller | The gateway refuses its certificate | Almost immediately for new calls |
| An agent is compromised | Security blocks its identity at the gateway | Almost immediately for new calls |
| A waiting task is cancelled | Its saved permission is deleted | Immediately |

"Almost immediately" needs a measured target. Calls already in progress may need to be stopped separately.

## What to record

Each call adds these to the [usage record](../docs/06-architecture.md#usage-record): the user's ID, the customer concerned if different, the calling app or agent, the permissions used, and the approval if there was one.

This makes it possible to answer, "Who saw this customer's data last month, through which apps and agents, and for which request?" Since these records are sensitive themselves, access to them should be limited and logged. **Never store the tokens.**
