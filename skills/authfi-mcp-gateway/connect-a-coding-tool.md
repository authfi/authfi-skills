---
type: Howto
title: "Connect a coding tool to the gateway"
description: "How a coding tool such as Claude Code or Codex registers with a project and connects to its tool door, from discovery alone."
tags: [authfi, mcp, dynamic-client-registration, coding-tool, discovery, oauth]
sources:
  - id: quickstart-mcp
    resource: https://authfi.io/docs/quickstart/mcp
    title: "Connect an agent to tools"
  - id: reference-discovery
    resource: https://authfi.io/docs/reference/discovery
    title: "Discovery documents"
---

# Connect a coding tool to the gateway

A coding tool connects to the tool door at `https://<project>.authfi.io/gateway/mcp`. It needs only the project's issuer: discovery names everything else.

## Known coding tools

These tools have fixed client IDs. They sign in with a loopback redirect on any port.

| Tool | Client ID |
| --- | --- |
| Claude Code | `authfi-tool-claude-code` |
| Codex | `authfi-tool-codex` |
| OpenCode | `authfi-tool-opencode` |
| Command-line tool | `authfi-tool-cli` |

## Any other client: dynamic registration

Discovery advertises `registration_endpoint`, `https://<project>.authfi.io/oauth/register` (RFC 7591), and `client_id_metadata_document_supported`.

- Registration is open. It accepts public clients with PKCE only.
- Redirect URIs are `https`, or `http` on a loopback address. A wildcard is refused.
- The first sign-in of a newly registered client needs the person's approval.

## The flow

1. Request the tool door with no token. The `401` carries `WWW-Authenticate: Bearer resource_metadata="..."`.
2. Read the protected-resource metadata at `/.well-known/oauth-protected-resource/gateway/mcp`. It names the door as `resource` and the project as the authorization server.
3. Read `/.well-known/oauth-authorization-server` and register at `registration_endpoint` if the client has no ID.
4. Sign the person in with the authorization code flow and PKCE `S256`, with `resource` set to the door. The token's audience is the door, `<issuer>/gateway/mcp`.
5. Call the door with `Authorization: Bearer <token>`. A token bound to a key is sent as `Authorization: DPoP <token>` with a proof. A refused tool call is a normal MCP result with `isError` true. A missing or invalid token is `401`.

A coding tool connected this way also gets setup guidance: see `authfi-setup-with-mcp`.

## Detail

[Connect an agent to tools](https://authfi.io/docs/quickstart/mcp) and [Discovery documents](https://authfi.io/docs/reference/discovery)
