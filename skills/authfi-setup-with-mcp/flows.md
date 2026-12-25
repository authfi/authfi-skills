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
| `saml-app` | An application that speaks SAML, with the project as its identity provider | `manage:saml` |
| `sso-oidc-provider` | People sign in through an OpenID Connect or social identity provider | `manage:connections` |
| `saml-connection` | People sign in through a company SAML identity provider | `manage:saml` |
| `scim-token` | A SCIM token, so an identity provider provisions people and groups | `manage:connections` |
| `mcp-server` | A tool server connected to the project's gateway | `manage:connections` |
| `model-provider` | A model provider behind the gateway's model door | `manage:connections` |
| `cloud-account` | A cloud account the project gets short-lived roles in, without stored keys | `manage:connections` |
| `register-agent` | An AI agent tied to the workload it runs in, with its first permissions | `manage:agents` |
| `connect-cluster` | A Kubernetes cluster connected for Zero-Code | `manage:clusters` |
| `webhook` | An HTTPS endpoint that receives the project's events | `manage:connections` |
| `custom-domain` | The project served on the customer's own domain | `write:config` |
| `create-project` | A new project in the account | Being an owner of the account |

## Detail

How the gateway authenticates the assistant: `authfi-mcp-gateway`. What each console page requires is on its documentation page under <https://authfi.io/docs/>.
