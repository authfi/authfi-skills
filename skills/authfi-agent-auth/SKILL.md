---
name: authfi-agent-auth
type: Skill
title: "AI agent identity with AuthFI"
description: "Use when giving an AI agent its own AuthFI identity, signing it in from the workload it runs in, limiting what it may do, asking a person to approve an action, checking agent tokens, or turning off and revoking an agent."
tags: [authfi, ai-agent, private-key-jwt, ciba, approvals, capabilities]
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
  - id: agents-limits
    resource: https://authfi.io/docs/agents/limits
    title: "Limit what an agent may do"
  - id: agents-approvals
    resource: https://authfi.io/docs/agents/approvals
    title: "Ask before a sensitive action"
  - id: agents-mcp-gateway
    resource: https://authfi.io/docs/agents/mcp-gateway
    title: "The MCP gateway"
  - id: reference-errors
    resource: https://authfi.io/docs/reference/errors
    title: "Errors"
---

# AI agent identity with AuthFI

An AI agent in AuthFI is an identity of its own, with its own key, its own permissions and a named owner or group. A new agent is tied to the workload it runs in, and each running instance proves where it runs and a key of its own, then receives an access token that lasts 15 minutes and that only that instance can use. AuthFI holds the agent's identity: there is no password, API key or key file to keep. The standards under it are OAuth 2.0 with `private_key_jwt` (RFC 7523), RFC 9068 access tokens, RFC 8707 resource indicators and DPoP (RFC 9449).

## A person registers the agent

Registering an agent and creating its permissions is a step a person does in the console: **Identity > Agents > Register agent**, then confirms. **A coding assistant never registers an agent, mints a secret or changes a sign-in method itself.** It gives the person the console path and waits.

## What you need from the developer

- The project's issuer.
- The agent ID, which starts with `agt_`. The **Done** step of the registration shows it, with the environment the agent's process needs.
- Where the agent runs, as registered: a connected Kubernetes cluster with namespace and service account, a Google Cloud service account, an AWS role, or a key on one workstation.

## Rules that apply every time

1. **An agent holds a key, never a shared secret.** Nothing secret is issued at registration. Every sign-in uses a fresh credential from where the agent runs, accepted once.
2. **Use the SDK in the agent's workload.** It signs the instance in, renews the token and adds the proof of the instance's key to each gateway request. Do not copy a token out of a running agent.
3. **A client assertion is built for every request and accepted once.** It expires within 5 minutes and carries a new `jti`. Sending one again returns `invalid_client`.
4. **Name the gateway door in `resource`.** It becomes the token's `aud`, for example `https://<project>.authfi.io/gateway/mcp`. A token names one door. With no `resource`, the token is issued for the tool door. Any other target gets `invalid_target`.
5. **Send a bound token as `Authorization: DPoP <token>` with a DPoP proof.** The gateway refuses the same token as a `Bearer` credential.
6. **There is no refresh token.** When the access token expires, the instance signs in again.
7. **An agent starts with no permissions.** Everything not granted is denied. The console says _permission_ where the docs say _capability_.
8. **Tokens carry capability names, never their limits.** AuthFI checks limits each time the agent acts, so a changed limit applies to the next call.
9. **`approval_required` is not a failure.** The action waits for a person. An unanswered request expires, and expired means denied.
10. **A service must check `aud`.** Accept an agent token only when `aud` names that service.

## Two types of agent

| Type | Acts as | Answers to |
| --- | --- | --- |
| `delegated` | A named person | That person, its owner |
| `autonomous` | Itself | A group, its approval group |

The type is set at registration and appears in every token as `agent_type`.

## Files in this skill

| File | Read it when |
| --- | --- |
| [agent-sign-in.md](agent-sign-in.md) | You are helping a person register an agent, or the agent must sign in |
| [limits-and-decisions.md](limits-and-decisions.md) | You are granting capabilities, writing limits or reading a decision |
| [approvals.md](approvals.md) | The agent must ask before acting, or ask a named person |
| [verify-agent-tokens.md](verify-agent-tokens.md) | You must check an agent token, or the record of what an agent did |
| [revocation.md](revocation.md) | An agent must be turned off or revoked, or your service must hear about it |

For tool calls, load `authfi-mcp-gateway`. For every claim and error code, load `authfi-tokens-and-errors`.
