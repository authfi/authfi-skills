---
type: Howto
title: "Register an agent and sign it in"
description: "What a person does in the console to register an AI agent tied to its workload, and how the running agent signs in and gets a 15-minute access token."
tags: [authfi, ai-agent, workload, private-key-jwt, dpop, sdk]
sources:
  - id: quickstart-agent
    resource: https://authfi.io/docs/quickstart/agent
    title: "Give an AI agent an identity"
  - id: agents-how-it-works
    resource: https://authfi.io/docs/agents/how-it-works
    title: "How agent sign-in works"
  - id: agents-lifecycle
    resource: https://authfi.io/docs/agents/lifecycle
    title: "Manage an agent through its life"
  - id: reference-discovery
    resource: https://authfi.io/docs/reference/discovery
    title: "Discovery documents"
---

# Register an agent and sign it in

## Register the agent: a person does this

A person registers the agent in the console and confirms it. A coding assistant gives the person this path and waits.

1. Open **Identity > Agents** and select **Register agent**. The steps are **Name it**, **Where it runs**, **What it may do**, **Review** and **Done**. An agent that acts for a person also has **Who it acts for**.
2. On **Name it**, enter a **Name** and choose the kind: **Works on its own** (an `autonomous` agent, answered for by a group) or **Acts for a person** (a `delegated` agent, with an owner).
3. On **Where it runs**, choose where the agent runs. The agent can sign in only from there.

| Option | The person enters |
| --- | --- |
| **In a connected Kubernetes cluster (recommended)** | **Cluster**, **Namespace**, **Service account** |
| **As a Google Cloud service account** | **Service account e-mail** |
| **As an AWS role** | **IAM role ARN** |
| **A key on one laptop or workstation** | **Device key, public half** |

4. On **What it may do**, choose each permission, and under **Through the MCP gateway** the tools in **May call**. Everything not chosen is refused.
5. On **Review**, select **Register** followed by the agent's name. The **Done** step shows the **Agent id** and the environment the agent's process needs.

```bash
AUTHFI_ISSUER=https://acme.authfi.io
AUTHFI_AGENT_ID=agt_7f3a9c21
```

No secret is issued. A person also opens an observation window and approves the agent's configuration under the agent's **Approved configuration** section; the quickstart walks through it.

## Sign in from the workload

The AuthFI SDK (Node.js 22.12 or later, or Go 1.21 or later) signs the instance in from `AUTHFI_ISSUER`, `AUTHFI_AGENT_ID` and the credential of where it runs. In a Kubernetes pod that is a projected service-account token whose audience is the project's origin, read from `AUTHFI_SERVICE_ACCOUNT_TOKEN_FILE`.

```js
import { AuthFI } from "@authfi/sdk";
import { instanceFromEnv } from "@authfi/sdk/node";

const af = AuthFI.fromEnv(); // AUTHFI_ISSUER
const agent = await instanceFromEnv(af); // AUTHFI_AGENT_ID and the pod's credential
const gateway = agent.gateway();
```

The access token lasts 15 minutes, is signed `EdDSA`, and is bound to the key the instance holds. Use `gateway.fetch` for gateway requests: it sends `Authorization: DPoP <token>` with a proof for each request. See `authfi-mcp-gateway`.

## The standard under the sign-in

The sign-in follows `private_key_jwt` (RFC 7523). The client assertion is made with the agent's own key, so it has these parts. Read `token_endpoint` from `/.well-known/oauth-authorization-server` and the agent endpoints from `/.well-known/agent-configuration`.

| Part | Value |
| --- | --- |
| Header `alg` | `EdDSA` |
| `iss` and `sub` | The agent ID |
| `aud` | The token endpoint's full URL |
| `jti` | A new random value every time |
| `exp` | At most 5 minutes after `iat` |

## Check that it works

Decode the access token's payload. `iss` is your issuer, `client_id` is the agent ID, `agent_type` is `autonomous` or `delegated`, and `aud` names the gateway door.

## Troubleshooting

| What you see | Cause | Fix |
| --- | --- | --- |
| Sign-in is rejected | The pod does not run as the registered namespace and service account | The person checks **Namespace** and **Service account** on the agent's page |
| The agent is not admitted when it starts | No observation window is open and the run names no approved version | The person selects **Start observing** on **Approved configuration** |
| `invalid_client` | The agent is unknown or revoked, or the assertion did not verify | Check the clock, and that `jti` is new |
| `invalid_target` | `resource` names something other than a gateway door | Omit `resource`, or use the gateway URL |
| `unsupported_grant_type` | `grant_type` is missing or not one the endpoint offers | Use `client_credentials` |

## Detail

Complete runs in Node.js and Go: [Give an AI agent an identity](https://authfi.io/docs/quickstart/agent). The whole life of an agent: [Manage an agent through its life](https://authfi.io/docs/agents/lifecycle).
