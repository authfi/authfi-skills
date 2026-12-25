---
name: authfi-mcp-gateway
type: Skill
title: "Call tools through the AuthFI MCP gateway"
description: "Use when connecting an MCP tool server to an AuthFI project, granting tools to an AI agent, calling tools through the project's MCP gateway, or handling a denied call or one that needs approval."
tags: [authfi, mcp, ai-agent, tools, json-rpc, approvals]
sources:
  - id: quickstart-mcp
    resource: https://authfi.io/docs/quickstart/mcp
    title: "Connect an agent to tools"
  - id: agents-mcp-gateway
    resource: https://authfi.io/docs/agents/mcp-gateway
    title: "The MCP gateway"
  - id: reference-discovery
    resource: https://authfi.io/docs/reference/discovery
    title: "Discovery documents"
---

# Call tools through the AuthFI MCP gateway

Each project has a gateway for the Model Context Protocol (MCP) at `/gateway/mcp` on its issuer, for example `https://acme.authfi.io/gateway/mcp`. Agents connect to it instead of to each tool server. The gateway checks every call against what the agent was granted, holds the tool server's credential so the agent never sees it, makes a call wait for a person when a rule says so, and records each call.

## What you need from the developer

- The project's issuer.
- A registered agent and the AuthFI SDK in its workload. A person registers the agent in the console: load `authfi-agent-auth`.
- The tool server's URL, and the bearer token it expects if it needs one.

## Rules that apply every time

1. **Point the agent at the gateway URL, not at the tool server.**
2. **A bound agent sends `Authorization: DPoP <token>` with a DPoP proof for each request**, which the SDK's `gateway.fetch` does. The gateway refuses that token as a `Bearer` credential, so a token copied into `curl` fails. A token with no key binding is sent as `Bearer`. An agent token requested with no `resource` is issued for the tool door.
3. **Nothing is callable until it is granted.** A grant is on one tool. Granting one tool on a server does not grant the others.
4. **Tool names are `namespace.tool` in the console and `namespace__tool` from an agent.** The namespace you choose when you connect a server prefixes every tool on it. `tools/list` returns the `__` form, and `tools/call` takes either.
5. **The gateway answers these methods**: `initialize`, `ping`, `tools/list`, `tools/call`, and `resources/*` and `prompts/*` for the guided setup flows, as JSON-RPC 2.0 over HTTP `POST`, MCP revision `2025-06-18`.
6. **A refused call is a tool result, not an HTTP error.** It is an ordinary MCP result with `isError` true, so the model reads it and can change course. A missing, expired or invalid token is HTTP `401`.
7. **On "Waiting for approval", repeat the same call with `_authfi_approval_id`** once a person has approved. An approval is good for 15 minutes and for that call.
8. **On `401`, sign the agent in again.** The token is missing, expired or revoked. The SDK does this when the token ends.
9. **Each door has its own URL, all under `/gateway`.** Read the doors from discovery and build from the issuer only as a fallback. A token names one door as its audience (`<issuer>/gateway/mcp` or `<issuer>/gateway/llm`), and another door refuses it.

| Door | URL |
| --- | --- |
| Tools | `https://<project>.authfi.io/gateway/mcp` |
| Models, base URL | `https://<project>.authfi.io/gateway/llm` |
| Models, OpenAI shape | `https://<project>.authfi.io/gateway/llm/v1/chat/completions` |
| Models, Anthropic shape | `https://<project>.authfi.io/gateway/llm/v1/messages` |
| Agent to agent | `https://<project>.authfi.io/gateway/a2a` |
| Traces | `https://<project>.authfi.io/gateway/otlp/v1/traces` |

The protected-resource metadata for the tool door is at `/.well-known/oauth-protected-resource/gateway/mcp`.

## Files in this skill

| File | Read it when |
| --- | --- |
| [connect-and-call.md](connect-and-call.md) | You are connecting a tool server, granting a tool or making a call |
| [denials-and-approvals.md](denials-and-approvals.md) | A call was denied, needs approval or returned an error |
| [connect-a-coding-tool.md](connect-a-coding-tool.md) | A coding tool such as Claude Code or Codex must connect to the gateway itself |
