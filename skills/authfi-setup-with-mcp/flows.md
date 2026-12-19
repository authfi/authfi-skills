---
type: Reference
title: "The guided flows"
description: "The 14 guided setup flows of AuthFI's own tools server, one line each, and the permission each needs from the person who finishes it in the console."
tags: [authfi, mcp, setup, guided-flows, permissions]
sources:
  - id: agents-mcp-gateway
    resource: https://authfi.io/docs/agents/mcp-gateway
    title: "The MCP gateway"
---

# The guided flows

Read a flow at `authfi-guide://flow/<id>`, or start it with the prompt `setup_<id>` (hyphens become underscores). The assistant reads the flow and runs `setup_check`. The person finishes in the console, so the right-hand column is what that person must be allowed to do. The console names any permission the person lacks.

| Flow id | What it sets up | The person needs |
| --- | --- | --- |
| `sign-in-methods` | Which ways people sign in, and the second factor | The `write:config` permission |
| `register-app` | An application people sign in to, with its redirect URIs | Permission to add applications (`manage:apps`) |
| `saml-app` | An application that speaks SAML, with the project as its identity provider | Permission to add applications, and a plan that includes SAML |
| `sso-oidc-provider` | Staff sign in through an OpenID Connect identity provider | `manage:connections` or `manage:saml` |
| `saml-connection` | Staff sign in through a SAML identity provider | `manage:connections` or `manage:saml` |
| `scim-token` | A SCIM token, so an identity provider or an application provisions people | A plan that includes SCIM, and the permission the console names |
| `mcp-server` | A tool server connected to the project's gateway | Permission to manage the gateway |
| `model-provider` | A model provider behind the gateway's model door | `manage:connections` |
| `cloud-account` | A cloud account the project gets short-lived roles in, without stored keys | The permission the console names |
| `register-agent` | An AI agent tied to the workload it runs in, with its first permissions | Permission to manage agents |
| `connect-cluster` | A Kubernetes cluster connected for Zero-Code | `read:kubernetes` |
| `webhook` | An HTTPS endpoint that receives the project's events | Access to **Settings > Connections** |
| `custom-domain` | The project served on the customer's own domain | The permission the console names |
| `create-project` | A new project in the account | `manage:billing` on the account |

## Detail

How the gateway authenticates the assistant: `authfi-mcp-gateway`. What each console page requires is on its documentation page under <https://authfi.io/docs/>.
