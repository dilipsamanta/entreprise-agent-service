# 2. Stages and discovery

[Registry home](README.md) · Previous: [The record](01-record.md) · Next: [Kubernetes design](03-kubernetes-design.md)

## The production flag

Anyone looking at the registry must be able to tell at once whether an agent is ready for real use. A yes/no flag does that, but it can't distinguish a new experiment from an old version being retired. Each version therefore has a **stage**, and the **production flag** is derived from it.

![Five stages from experimental to retired, showing who can find and call each one](images/stages.svg)

`production: true` means that the stage is exactly *production*. A deprecated version still serves its existing clients, but new clients shouldn't choose it, so its flag is false.

## Moving to production

The owner requests production, and the platform grants it when all of these pass:

- [ ] A named owner and support contact exist
- [ ] The platform ran the evaluation, and it met its targets
- [ ] Security scans passed, and the image is signed
- [ ] Access conditions and data types are declared and reviewed
- [ ] Its models are approved, and match the models it really calls
- [ ] Its internal architecture has been reviewed, especially any ability to act
- [ ] Every item it depends on is also in production
- [ ] Cost and speed have been measured
- [ ] There is a way to roll back

Low-risk agents could be approved automatically when every check passes. Agents that handle sensitive data or take actions should also need a person's approval.

Production can be withdrawn. If evaluation becomes out of date or a serious problem appears, the version is flagged and the owner is told. Security can block it immediately.

## Which stages may call which

| Caller | Experimental | Testing | Production | Deprecated |
|---|:---:|:---:|:---:|:---:|
| **Production** | Blocked | Blocked | If it meets the conditions | Existing clients |
| **Testing** | Blocked | If invited | Test access only | Blocked |
| **Experimental** | Same app only | Blocked | Test access only | Blocked |

**Test access** means a specific invitation from the owner, with low limits and, wherever possible, test data. Without it, an experiment could reach real customers' information through a production agent.

The most important cell is the first: nothing in production can depend on someone's experiment.

These rules come from the platform and apply on top of the owner's conditions. An owner can be stricter, but not looser.

## Visibility is separate from stage

Stage says whether an item is *ready*. Visibility says who may *see* it.

| Visibility | Who sees the record |
|---|---|
| **Private** | The owning app |
| **BU** | All apps in the owning BU |
| **Organization** | Everyone |

New items start as private. Security and platform administrators always see everything, and finance sees ownership and cost.

An item can be in production *and* private, such as an agent used only inside its own app. Seeing an item doesn't mean being allowed to call it. The caller must also meet its [conditions](01-record.md#authorization-publish-the-conditions).

## Effort should match the stage

Requiring every agent to be registered only works if registering is quick. An experiment shouldn't need a 200-case evaluation.

| Required information | Experimental | Testing | Production |
|---|:---:|:---:|:---:|
| Name, purpose, `buId`, `appId` | Yes | Yes | Yes |
| Login needs and data types | Yes | Yes | Yes |
| Models used, and whether it can change data | Yes | Yes | Yes |
| Internal architecture summary | | Yes | Yes |
| Access conditions | | Yes | Yes |
| Inputs, outputs, dependencies | | Yes | Yes |
| Test set and criteria | | Yes | Yes |
| Platform-run evaluation | | | Yes |
| Support level and rollback plan | | | Yes |

## Finding an item

| Who | How | Example |
|---|---|---|
| **People** | Search page with filters | "billing", production only, confidential data allowed |
| **Client systems** | API | List the items my app may use |
| **Agents** | The same API, offered as a tool | Find an item I may call that can look up an order |

Search returns production items by default. Other stages appear only when asked for, and are clearly labeled.

```http
GET /v1/items?q=billing&type=agent&production=true
GET /v1/items/finance/billing-agent/versions/1.4.0
GET /v1/items?callableBy=customer-care/support-assistant
GET /v1/items?buId=BU-020
GET /v1/items?appId=APP-1042&production=true
GET /v1/items?model=example-large&production=true
GET /v1/items?canChangeData=true
```

Results should be ordered by relevance first, then by trust level and usage. Showing usage and the number of clients helps people see what others rely on.

**Agents need tighter limits than people.** An agent sees only items whose conditions it meets. Item descriptions are written by other teams, so a harmful one could try to influence the agent reading it. Descriptions should be treated as information, never as instructions.
