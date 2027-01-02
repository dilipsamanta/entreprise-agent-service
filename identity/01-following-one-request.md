# 1. Following one request

[Identity home](README.md) · Next: [Special cases](02-special-cases.md)

## Two kinds of proof

| | Certificate | Pass (token) |
|---|---|---|
| **Proves** | Which app or agent is calling | Which person it is acting for, and that it met the conditions |
| **Everyday comparison** | An employee's badge | A visitor pass |
| **Belongs to** | One app or agent | One caller, one customer, and one destination |
| **Lasts** | Hours, and is renewed automatically | About five minutes |

Both are needed. With only a certificate, the Support assistant could ask about any customer. With only a token, anyone who stole it could use it.

## Step by step

1. **The customer logs in** to the Support assistant through the normal customer login.
2. **The assistant asks the token service for a pass to the Billing agent.** It shows its certificate and the customer's login token.
3. **The token service checks the Billing agent's conditions** in the registry:
   - Is the assistant registered, and in production?
   - Is the customer's login valid?
   - Does the customer have the `billing.read` permission?
4. **The assistant calls the Billing agent** through agentgateway, which checks the certificate and the pass.
5. **The Billing agent checks the pass itself,** then returns only bills that belong to customer 84121.
6. **The assistant does the same for Order lookup,** with a second pass and that item's own conditions. It can do this at the same time.
7. **The assistant combines the answers** and replies to the customer.

The two providers never communicate with each other. A platform library should handle the passes, so teams don't write that code.

## What if a condition isn't met?

The token service refuses, and says which condition failed, for example "the caller must be in production". The client team can fix this without contacting the owner.

The message shouldn't reveal anything about the customer or their data.

## What is inside the Billing agent's pass

```json
{
  "iss": "https://tokens.platform.example",
  "sub": "customer:84121",
  "aud": "finance/billing-agent",
  "permissions": ["billing.read"],
  "exp": 1798884300,
  "txn": "req-7f3a91",
  "caller_app_id": "APP-1007",
  "caller_bu_id": "BU-010",
  "caller_stage": "production",
  "act": {
    "sub": "spiffe://example.org/ns/support-assistant/sa/support-assistant"
  }
}
```

| Field | Plain meaning |
|---|---|
| `iss` | Who issued the pass |
| `sub` | Who is asking |
| `aud` | The one place it works |
| `permissions` | What it allows |
| `exp` | When it expires |
| `txn` | The customer request it belongs to, for tracing |
| `caller_app_id`, `caller_bu_id`, `caller_stage` | Facts about the caller, filled in from the registry |
| `act` | The certificate identity of the app or agent carrying it |

The caller can't choose its own app ID or stage. The token service looks them up from its certificate.

The pass holds a customer ID, and not the customer's name, email, or other personal details.

## Each pass is narrow

![The customer can do four things. The Billing agent's pass allows one of them, and Order lookup's pass allows another](images/permissions.svg)

A pass contains only permissions that the customer has **and** that this agent's conditions ask for. An agent can therefore never do more than the customer could do alone, and usually much less.

## Who checks what

| Check | Token service | agentgateway | Provider |
|---|:---:|:---:|:---:|
| Is the caller's certificate valid? | Yes | Yes | |
| Are the item's conditions met? | Yes | Yes | |
| Is the pass genuine, unexpired, and meant for this item? | | Yes | Yes |
| Is the pass being used by its named carrier? | | Yes | |
| Is the caller within its limits? | | Yes | |
| **May this customer see this particular record?** | | | **Yes** |

Some checks are repeated on purpose, so one mistake doesn't open everything. The last check can't be moved, because only the provider knows who owns each record.

## What this protects against, and what it doesn't

| Situation | Result |
|---|---|
| A hidden instruction makes the assistant ask for someone else's bill | The Billing agent refuses, because the pass names customer 84121 |
| The Billing agent is tricked into looking for orders | It has no pass for Order lookup, and its own pass allows only billing |
| Another app steals a pass | The gateway refuses, because the certificate doesn't match |
| An app that doesn't meet the conditions tries to call | The token service and the gateway both refuse |
| The Support assistant is fully taken over by an attacker | **Partly limited.** The attacker could act for customers who are logged in at that moment, within their permissions, until security blocks the assistant. |
| An agent gives a wrong answer about the right customer | **Not covered.** That is a matter for [evaluation](../registry/01-record.md#evaluation-enough-detail-to-judge). |

## Options we considered

| Option | Advantage | Problem |
|---|---|---|
| **A. Trust what the client says** | Very simple | One bad client can read anyone's data |
| **B. Send the customer's login token to every agent** | Simple, and the customer is proven | Every agent holds a powerful token that works in many places |
| **C. One shared token for the whole request** | Fewer calls to the token service, and good tracing | It works at every agent, so it isn't limited to one |
| **D. A separate token for each agent** | Narrow, traceable, and tied to one caller and destination | More requests, and a token service that must be reliable |

**We chose D.** The MCP specification points the same way: a tool server must accept only tokens issued for that server, and must not pass them on. Options B and C conflict with that.

Option C is being standardized as OAuth Transaction Tokens, which was still a draft when we checked. We borrow its idea of one transaction ID that stays the same throughout the request.

## Sources

Read on 2 January 2027, partly in summary form: [RFC 8693, token exchange](https://www.rfc-editor.org/rfc/rfc8693.html), [Transaction Tokens draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/), [MCP authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization), [MCP security guidance](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices).
