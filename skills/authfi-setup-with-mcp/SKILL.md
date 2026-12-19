---
name: authfi-setup-with-mcp
type: Skill
title: "Set up a project with guided flows from a coding assistant"
description: "Use when a coding assistant is connected to a project's gateway and the developer wants to set up sign-in methods, an application, a SAML or OIDC connection, SCIM, a tool server, a model provider, a cloud account, an agent, a cluster, a webhook, a custom domain or a project, or asks what the authfi tools do."
tags: [authfi, mcp, setup, guided-flows, coding-assistant, authfi-guide]
sources:
  - id: agents-mcp-gateway
    resource: https://authfi.io/docs/agents/mcp-gateway
    title: "The MCP gateway"
  - id: quickstart-mcp
    resource: https://authfi.io/docs/quickstart/mcp
    title: "Connect an agent to tools"
---

# Set up a project with guided flows from a coding assistant

A coding assistant connected to `https://<project>.authfi.io/gateway/mcp` also gets setup guidance from AuthFI's own tools server. It is registered in the project as the server named `authfi`, so its tools are `authfi__<tool>` on the wire. To connect the assistant, load `authfi-mcp-gateway` (`connect-a-coding-tool.md`).

## What the server offers

| Kind | Name | Use |
| --- | --- | --- |
| MCP resource | `authfi-guide://flow/<id>` | The guide for one flow. The 14 flows are in [flows.md](flows.md). |
| MCP resource | An offers document, and a cryptography document | Reference documents the flows draw on |
| MCP prompt | `setup_<flow>` | A prompt that starts a flow. Hyphens in the flow id become underscores: `setup_register_app`. |
| Tool | `setup_check` | A dry run. It validates values against the console's rules and refuses a secret. |
| Tool | `login_methods_get` | Read-only. The project's current sign-in methods. |
| Tool | `login_methods_plan` | Read-only. Returns the diff for a change and the console path that applies it. |
| Tool | `application_register` | A dry run unless `apply` is true. Registers only `spa` and link applications and never returns a secret. |

## Rules that apply every time

1. **Read the flow first.** Fetch `authfi-guide://flow/<id>` before you propose anything.
2. **Run `setup_check` before any write.** Fix what it reports.
3. **Never ask for or print a secret.** A client secret, a SCIM token, a provider key and a webhook secret are shown once in the console, to the person.
4. **The person finishes the change in the console.** There they confirm it is them, and any secret is shown once. Give them the console path, then wait.
5. **`application_register` handles `spa` and link applications only.** A `web` or `m2m` application stays the person's, in the console.
6. **Plan, then apply.** For sign-in methods, call `login_methods_get`, then `login_methods_plan`, and show the person the diff. The plan names the console path.
7. **Registering an agent is the person's step.** The assistant never registers an agent, mints a secret or changes a sign-in method itself. See `authfi-agent-auth`.
8. **A refused tool call is a normal MCP result** with `isError` true, not an HTTP `403`. A missing or invalid token is `401`.

## Files in this skill

| File | Read it when |
| --- | --- |
| [flows.md](flows.md) | You need the flow for a task, and what the person must be allowed to do |
