# 5. Security and governance

[Home](../README.md) · Previous: [Cost and chargeback](04-cost-and-chargeback.md) · Next: [Architecture](06-architecture.md)

BUs have different customers, so the biggest risk is one BU's agent exposing data to someone who shouldn't see it.

## Three checks on every call

| Check | Question | Example |
|---|---|---|
| **App** | Is this app approved to use this item? | The Support assistant is approved for the Billing agent |
| **Person** | May the end user see this data? | This customer may see only their own invoices |
| **Purpose** | Is the use within what was approved? | Approved for support, not marketing |

App approval alone isn't enough. If the Billing agent can read every invoice, then a client app could ask about any customer. **The end user's identity must travel with the request, and the system holding the data must check it.** An agent must never be able to give someone access they don't already have.

The gateway confirms who the app and the end user are. The system holding the data decides what that person may see. Purpose is mainly controlled through the approval, audit, and periodic review.

## Requesting access

1. The client states the purpose, the data needed, the expected volume, and a budget.
2. The owning team approves or declines. Sensitive data also needs approval from the data owner or security.
3. Access is granted to one app for a limited period, then reviewed.
4. The owner can withdraw access, and security can block an item immediately.

Low-risk items, such as a public holiday lookup, could be approved automatically so that the process doesn't become a bottleneck.

## Risks and controls

| Risk | Control |
|---|---|
| Hidden instructions in a document or message trick an agent | Limit what the agent *can* do through allowed tools and network rules, not through prompts alone |
| An agent takes a harmful action | Require a person to approve payments, deletions, and external messages |
| Data moves between BUs without permission | End-user checks, data labels, and approval by the data owner |
| Agents call each other in loops or run up cost | Limits on depth, time, and spend for the whole request |
| A malicious or vulnerable package is published | Scanning, signing, and allowing only signed versions to run |
| A skill contains harmful instructions or scripts | Review and scan skills like code, since they run with the *client's* permissions |
| Model or tool keys leak | Gateways hold the keys, and agents never receive them |
| Logs expose customer data | Mask sensitive fields, restrict access, and limit how long logs are kept |

## Agents calling other agents

Chained agents are powerful, but errors add up. If each of five steps succeeds 95% of the time, and failures are independent, the whole chain succeeds only about 77% of the time. The proposal is to:

- start with clients calling agents, and agents calling tools
- allow agent-to-agent calls only for approved pairs
- limit how many calls deep a request can go
- keep a complete trace of each request

## Who is responsible for what

| Role | Responsible for |
|---|---|
| **Provider team** | Quality, support, data use, and incidents for its items |
| **Client team** | Whether the item suits its use, its own customers' experience, and its spend |
| **Platform team** | Registry, gateways, test service, and metering |
| **Security and risk** | Policies, high-risk approvals, and emergency blocks |
| **Finance** | Chargeback rules and reconciliation |
| **Marketplace council** | Standards and disputes, with a member from each participating BU |

When something goes wrong across BUs, the client team leads communication with its customers, and the owner of the failing item leads the fix. The trace shows which item that was.
