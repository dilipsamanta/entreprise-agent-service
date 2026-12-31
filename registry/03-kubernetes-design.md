# 3. Kubernetes design

[Registry home](README.md) · Previous: [Stages and discovery](02-stages-and-discovery.md) · Next: [Building on agentregistry](04-building-on-agentregistry.md)

![A route controller creates routes only for registered items, and all calls between app namespaces pass through agentgateway](images/kubernetes.svg)

**The registry decides. The controller translates. The gateway enforces.**

## Components

| Component | Job |
|---|---|
| **Registry** | Web page and API for records, approvals, and search |
| **Database** | PostgreSQL, holding records and their full history |
| **Evaluation runner** | Runs test sets as isolated Kubernetes jobs |
| **Route controller** | Watches the registry, then creates and removes gateway routes and rules |
| **agentgateway** | Carries every call between agents, and from agents to tools |

## Following one call

In the diagram, the Support assistant needs help with a billing question.

1. The **Support assistant** calls the Billing agent's address on agentgateway.
2. The gateway confirms the caller's identity and approval, then forwards the call to the **Billing agent** using A2A.
3. The Billing agent needs an order, so it calls agentgateway again.
4. The gateway makes the same checks for *this* caller, then forwards the call to **Order lookup** using MCP.

If Order lookup were an agent instead of a tool, step 4 would work the same way, using A2A. No agent ever needs another agent's direct address.

## Making the rule unavoidable

"Every agent must be registered" needs more than a policy document. Three controls work together:

| Control | What it stops |
|---|---|
| **Deployment check:** an admission policy rejects workloads in agent namespaces that have no valid registry ID | Deploying without registering |
| **Network policy:** agent pods can reach only the gateways, DNS, and their own declared data stores, and accept traffic only from the gateway | Going around the gateway |
| **Model access:** model keys are held by a gateway and never given to agents | Running a useful agent outside the platform |

Only the route controller may create agent routes, so nobody can add one by hand.

Network policies work only if the cluster's network plugin enforces them. Without that, Kubernetes accepts the policies and nothing is blocked, so this must be tested. Agents that call outside services need a separate, explicitly approved exit route.

## BU and App IDs on workloads

Each agent's namespace and pods carry the same IDs as its registry record:

```yaml
metadata:
  labels:
    registry.example.com/bu-id: BU-020
    registry.example.com/app-id: APP-1042
    registry.example.com/item: billing-agent
    registry.example.com/version: 1.4.0
```

The deployment check compares these labels with the registry and rejects a mismatch. Cost tools can then group compute by BU and app.

Labels are for grouping, not for proving identity. The gateway identifies a caller from its certificate, and the platform looks up the matching `appId` in the registry. An agent never states its own IDs in a request, because it could claim to be another app and pass on its costs.

## From record to route

For each approved version, the controller creates resources like these. They are based on agentgateway's documentation and **haven't been tested**.

```yaml
# Where the agent runs
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayBackend
metadata:
  name: billing-agent
  namespace: billing-app
spec:
  a2a:
    host: billing-agent.billing-app.svc.cluster.local
    port: 9090
---
# The address that clients use
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: billing-agent
  namespace: billing-app
spec:
  parentRefs:
    - name: agentgateway-internal
      namespace: agentgateway-system
  rules:
    - matches:
        - path: { type: PathPrefix, value: /agents/finance/billing-agent }
      filters:
        - type: URLRewrite
          urlRewrite:
            path: { type: ReplacePrefixMatch, replacePrefixMatch: / }
      backendRefs:
        - group: agentgateway.dev
          kind: AgentgatewayBackend
          name: billing-agent
---
# Who may call it, taken from the registry's approvals
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: billing-agent-callers
  namespace: billing-app
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: billing-agent
  traffic:
    authorization:
      action: Allow
      policy:
        matchExpressions:
          - 'source.spiffeId == "spiffe://example.org/ns/support-assistant/sa/support-assistant"'
```

MCP tools use the same pattern with an `mcp` backend, and access can be limited to individual tools. The documentation says all tool access is allowed by default, so the controller must always create a rule.

## Caller identity

Each agent gets its own Kubernetes service account and a certificate-based identity in the **SPIFFE** format. agentgateway documents SPIFFE client certificates and can use the caller's ID in its rules, as shown above.

This keeps two questions separate:

- the **certificate** proves *which agent is calling*
- a **token** carries *who it is acting for*

Production and test copies of an agent need different service accounts. Otherwise the gateway can't tell them apart, and the stage rules can't work.

## Applying the stage rules

The controller applies the rules from [Stages and discovery](02-stages-and-discovery.md#which-stages-may-call-which) when it builds each list of allowed callers. A production agent is never added to an experimental agent's list, so the gateway blocks the call without needing to understand stages.

When a stage or approval changes, the controller updates the affected routes. For urgent blocks, the delay between a decision and its enforcement should be measured and have a target.

## Internal and outside traffic

- **Inside the cluster:** agents use an internal gateway address that isn't reachable from outside.
- **From outside:** clients enter through a separate gateway with its own login, limits, and protection. Only items marked for outside use get a route there.

## Why not store records as Kubernetes resources?

It is tempting to make each record a custom resource. A mix works better:

| Database | Kubernetes resources |
|---|---|
| Records, evaluation history, approvals, usage | Deployments, routes, and access rules |
| Needs search, reports, and years of history | Needs to match what is running now |
| Can cover several clusters | Belongs to one cluster |

## When something fails

| Failure | Effect |
|---|---|
| **Registry or database down** | No search, registration, or approval changes. Existing calls continue. |
| **Controller down** | Existing routes stay. Changes wait, *including urgent blocks*, so there must be a manual way to block an agent. |
| **Gateway down** | Calls between agents stop. Run several copies across zones. |
| **Record and cluster disagree** | The controller restores the registry's version and raises an alert. |

## To test first

1. **An internal-only gateway.** agentgateway lets us override its generated Service, so `type: ClusterIP` should work, but its documentation doesn't show this.
2. **SPIFFE identity** on calls between agents, together with a user token.
3. **Streaming and long-running A2A tasks** through the gateway.
4. **The time from an urgent block to its enforcement**, including calls already in progress.
5. **Network policies** that really stop a direct call between two agents.

## Sources

Read on 31 December 2026, when the documentation was labeled version 1.9.x: [connecting to an agent](https://agentgateway.dev/docs/kubernetes/latest/documentation/agent/a2a.md), [authorization](https://agentgateway.dev/docs/kubernetes/latest/documentation/security/authorization.md), [tool access](https://agentgateway.dev/docs/kubernetes/latest/documentation/mcp/tool-access.md), [client certificates and SPIFFE](https://agentgateway.dev/docs/kubernetes/latest/documentation/setup/listeners/mtls.md), [customizing the proxy](https://agentgateway.dev/docs/kubernetes/latest/documentation/setup/customize/options.md).
