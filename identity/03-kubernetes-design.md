# 3. Kubernetes design

[Identity home](README.md) · Previous: [Special cases](02-special-cases.md)

This page is for engineers. The examples are based on documentation and **haven't been tested**.

## Components

| Component | Job |
|---|---|
| **Identity provider** | Existing login for customers and employees |
| **Workload identity (SPIFFE)** | Gives every client app and agent its own certificate, for example through SPIRE or a service mesh |
| **Token service** | Checks requests against the registry and issues passes |
| **Platform library or sidecar** | Requests passes for the caller, so teams don't handle it |
| **agentgateway** | Checks the certificate and the pass on every call |
| **Registry** | Holds each item's conditions, and the app, BU, and stage of every caller |

## Caller identity

Each client app and agent in the cluster runs under its own Kubernetes service account. Its SPIFFE ID is based on the namespace and service account:

```
spiffe://example.org/ns/support-assistant/sa/support-assistant
```

- The registry links each ID to one `appId` and stage. Client apps need this short entry too, even if they publish nothing.
- Callers never share a service account, and production and test copies use different ones.
- Certificates are short-lived and renewed automatically, so there are no long-lived passwords to manage.

## Requesting a pass

The library sends a standard token exchange request (RFC 8693) over a connection secured by the caller's certificate:

```http
POST /token
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<customer login token>
&subject_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=finance/billing-agent
&scope=billing.read
```

The token service then:

1. reads the caller's identity from the **certificate**, and never from the request body
2. looks up the caller's app, BU, and stage in the registry
3. confirms that the customer's login is valid, and was issued *to this caller*
4. checks the Billing agent's published conditions
5. issues a pass for the Billing agent only, with just the permissions it needs

If an agent calls another agent, it sends the pass it received instead of a login token. The token service confirms that the pass was issued for that agent, and keeps the same customer, transaction ID, and paying app.

## Checks at the gateway

These policies work together with the [registry's route and conditions](../registry/03-kubernetes-design.md#from-record-to-route) for the Billing agent.

```yaml
# The pass must be genuine and meant for this agent
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: billing-agent-pass
  namespace: billing-app
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: billing-agent
  traffic:
    jwtAuthentication:
      mode: Strict
      preserveToken: true        # the agent also needs to read it
      providers:
        - issuer: https://tokens.platform.example
          audiences: [finance/billing-agent]
          jwks:
            remote:
              jwksPath: /keys
              cacheDuration: 5m
              backendRef:
                group: ""
                kind: Service
                name: token-service
                namespace: identity
                port: 8080
---
# The pass must be carried by the app or agent named in it
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: billing-agent-carrier
  namespace: billing-app
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: billing-agent
  traffic:
    authorization:
      action: Require
      policy:
        matchExpressions:
          - 'jwt.act.sub == source.spiffeId'
```

The documentation describes JWT checks, `source.spiffeId`, and `Require` rules, but doesn't show them combined like this, or spread over several policies on one route.

After the gateway, the Billing agent sees the **gateway's** connection and not the original caller's. Agents must therefore accept traffic only from the gateway, and read the caller from the pass.

## Could the gateway request the passes instead?

agentgateway can exchange tokens itself, which would mean less work for clients. Its documentation leaves two questions open:

- **Can it prove which app is calling?** It can forward a separate token for the carrier, but the documentation doesn't say whether the caller's certificate identity can be used.
- **Does it work for A2A agents?** The examples cover ordinary services and MCP tools only.

The documentation also warns that the exchange doesn't verify the incoming token's signature, so a JWT check must always be added.

We therefore start with the caller's library requesting passes. If tests answer both questions well, moving this to the gateway would be simpler.

## Choosing a token service

| Option | Advantage | Check first |
|---|---|---|
| **Existing identity product** | Nothing new to run | Can it issue a token for one agent, accept SPIFFE certificates, and add facts from the registry? Support varies. |
| **Small service of our own** | Fits the registry's rules exactly | It is security-critical, so it needs expert review and careful key handling |

Direct calls make this easier, because there is no chain of agents to record. Try the existing product first. Writing our own should be the last choice, and even then it should use a well-tested token library.

## Reliability

| Failure | Effect | Response |
|---|---|---|
| **Token service down** | No new passes, so most calls stop within minutes | Run several copies, and never skip the check |
| **Registry down** | The token service can't look up conditions | Use a recent local copy for a limited time |
| **Certificates not renewed** | Apps and agents lose their identity | Alert well before they expire |
| **Signing key leaked** | An attacker could create passes | Replace the key quickly, and practice doing it |
| **Clocks out of step** | Valid passes are refused | Keep clocks in sync, and allow a few seconds' difference |

When identity can't be proven, the call is refused. This makes the token service as important as the gateway.

To reduce traffic, the library can reuse a pass until it expires, but only for the same customer, destination, permissions, and request.

## To test first

1. **The wrong customer:** make the Support assistant ask for another customer's bill. The Billing agent must refuse.
2. **The stolen pass:** use a pass from a different app. The gateway must refuse.
3. **The wrong destination:** send the Billing agent's pass to Order lookup. It must be refused.
4. **The missing user:** call an item that needs a user without one. It must be refused.
5. **The unmet condition:** call from an app that isn't in production. It must be refused.
6. **SPIFFE and JWT rules together** in agentgateway, for both A2A and MCP.
7. **The added delay** of getting a pass for each call.
8. **Streaming answers and long tasks** that outlast a pass.

The first five should run as automated tests in every environment, because a mistake in them exposes customer data.

## Sources

Read on 2 January 2027: agentgateway documentation on [token exchange](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/backend-authn/token-exchange/standard.md), [token exchange for MCP](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/backend-authn/token-exchange/mcp.md), [JWT setup](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/extauth/jwt/setup.md), [authorization](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/authorization.md), and [client certificates](https://agentgateway.dev/docs/kubernetes/latest/documentation/setup/listeners/mtls.md). Also [SPIFFE concepts](https://spiffe.io/docs/latest/spiffe-about/spiffe-concepts/).
