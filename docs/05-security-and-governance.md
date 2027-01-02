# 5. Security and governance

[Home](../README.md) · Previous: [Cost and chargeback](04-cost-and-chargeback.md) · Next: [Architecture](06-architecture.md)

BUs have different customers, so the biggest risk is one BU's agent exposing data to someone who shouldn't see it.

## Two questions on every call

| Question | Who decides | Example |
|---|---|---|
| **May this caller use this item?** | The owner's published conditions, checked by the platform | The Support assistant is registered, in production, and acting for a logged-in customer |
| **May this person see this data?** | The system that holds the data | This customer may see only their own invoices |

Meeting the conditions isn't enough by itself. If the Billing agent can read every invoice, then a client app could ask about any customer. **The end user's identity must travel with the request, and the system holding the data must check it.** An agent must never be able to give someone access they don't already have. The [Identity design](../identity/README.md) explains how this works.

## Access by published conditions

Every agent and tool states how callers prove who they are, and what they need in order to call it. **Anyone who meets the conditions can call it**, with no request and no waiting.

| Condition | Example |
|---|---|
| **Caller** | A registered app or agent, in production |
| **BU** | Any BU, or only certain ones |
| **End user** | A logged-in customer is required |
| **Permission** | The user has `billing.read` |
| **Limits** | 60 calls a minute for each app |
| **Owner approval** | Not needed for most items |

- **The platform checks the conditions on every call,** so a caller that stops meeting them, for example by leaving production, loses access within minutes.
- **Conditions must be things the platform can check.** "Only for good reasons" isn't a condition. Rules about purpose, such as "not for marketing", are stated as terms of use and enforced through audit.
- **Owners see who is calling,** can change their conditions, and can block a caller that misuses the item. Security can block anyone.
- **Tightening conditions needs notice,** because it can break existing clients. Urgent security changes are the exception.

**Owner approval is itself a condition.** An owner can require it for items that move money, change data, or expose very sensitive information. It should be rare, because each one adds a delay.

The risk is an owner setting conditions that are too open. New items therefore start with strict defaults, and security reviews the conditions of any item that handles sensitive data.

## Risks and controls

| Risk | Control |
|---|---|
| Hidden instructions in a document or message trick an agent | Limit what the agent *can* do through allowed tools and network rules, not through prompts alone |
| An agent takes a harmful action | Require a person to approve payments, deletions, and external messages |
| Data moves between BUs without permission | End-user checks, data labels, and a security review of access conditions |
| Agents call each other in loops or run up cost | Limits on depth, time, and spend for the whole request |
| A malicious or vulnerable package is published | Scanning, signing, and allowing only signed versions to run |
| A skill contains harmful instructions or scripts | Review and scan skills like code, since they run with the *client's* permissions |
| Model or tool keys leak | Gateways hold the keys, and agents never receive them |
| Logs expose customer data | Mask sensitive fields, restrict access, and limit how long logs are kept |

## Agents calling other agents

Normally, the client calls each agent and combines the answers. An agent *may* call another agent or tool if it meets that item's conditions, like any other caller. This should be the exception, because errors add up. If each of five steps succeeds 95% of the time, and failures are independent, all five succeed only about 77% of the time.

An agent that calls others must:

- list them in the registry
- **have conditions at least as strict as theirs,** so a caller can't use it to reach something it couldn't call directly
- limit how many further calls a request can cause
- keep a complete trace of each request

## Who is responsible for what

| Role | Responsible for |
|---|---|
| **Provider team** | Quality, access conditions, support, data use, and incidents for its items |
| **Client team** | Whether the item suits its use, its own customers' experience, and its spend |
| **Platform team** | Registry, gateways, test service, and metering |
| **Security and risk** | Policies, review of sensitive access conditions, and emergency blocks |
| **Finance** | Chargeback rules and reconciliation |
| **Marketplace council** | Standards and disputes, with a member from each participating BU |

When something goes wrong across BUs, the client team leads communication with its customers, and the owner of the failing item leads the fix. The trace shows which item that was.
