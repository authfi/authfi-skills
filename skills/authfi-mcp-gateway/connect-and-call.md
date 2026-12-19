---
type: Howto
title: "Connect a tool server and call a tool"
description: "Connect an MCP tool server to the gateway, grant a tool to an agent, and list and call tools with the agent's access token."
tags: [authfi, mcp, tools, grant, tools-list, tools-call]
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

# Connect a tool server and call a tool

## Connect the tool server

In the console, open **AI > Tools**, select the **Servers** tab, and select **Connect a server**.

| Field | Enter |
| --- | --- |
| **Namespace** | One short name: letters, digits and dashes. It prefixes every tool's name. |
| **Server URL** | Where the tool server is reached |
| **Transport** | **Streamable HTTP**, **SSE** or **Agent2Agent**, whichever the tool server uses |
| **How it authenticates the gateway** | **Bearer token** or **No credential** |
| **Whose credential** | **One shared credential** or **Each user's own** |
| **Credential** | The token the tool server expects |

Select **Register**. The gateway reads the server's tools and lists each one as `namespace.tool` on the **Tools** tab. An agent sees the same tool as `namespace__tool`, the namespace, two underscores and the tool, and may call it by either name.

## Grant a tool

On the **Tools** tab, select **Say who may call a tool**. Choose the kind of caller (an AI agent, a person or a group), choose the caller, tick the tools under **May call**, and select the **Grant** button, which counts the tools you ticked. A grant to a group reaches every member of it. For a model, tick it or type it as `provider/model`.

## Find the gateway URL

On the **Overview** tab, under **Where the agents connect**, **Gateway** is the URL the agent calls: `https://acme.authfi.io/gateway/mcp`. It is also `resource` in `/.well-known/oauth-protected-resource`.

## List the tools

An agent's token is bound to the key of the instance that signed in, so each request carries `Authorization: DPoP <token>` and a `DPoP` proof for that method, URL and token. The SDK adds both and answers the gateway's `DPoP-Nonce`. Call the gateway from the agent with the SDK, not with a token copied into `curl`.

```js
import { AuthFI } from "@authfi/sdk";
import { instanceFromEnv } from "@authfi/sdk/node";

const agent = await instanceFromEnv(AuthFI.fromEnv());
const gateway = agent.gateway();

async function rpc(id, method, params) {
  const res = await gateway.fetch(gateway.mcpUrl, {
    method: "POST",
    headers: { "content-type": "application/json", accept: "application/json, text/event-stream" },
    body: JSON.stringify({ jsonrpc: "2.0", id, method, params }),
  });
  return (await res.json()).result;
}

const listed = await rpc(1, "tools/list");
```

`tools/list` returns every tool, each marked with what would happen if this agent called it.

| `io.authfi/governance` | Meaning |
| --- | --- |
| `no_policy_restriction` | This agent may call it |
| `may_require_approval` | A person may have to approve, depending on the arguments |
| `never_allowed` | This agent's call is denied |

The decision itself is made on each call, with its arguments.

## Call a tool

```js
const result = await rpc(2, "tools/call", {
  name: "tickets__reply",
  arguments: { ticket: "4821", text: "On it." },
});
console.log(gateway.readResult(result).kind);
```

The gateway checks the call, forwards it to the tool server with the tool's own credential, and returns the tool's result.

## Check that it works

In the console, open **AI > Tools** and select the **Overview** tab. "Recent calls" lists each call with **When**, **Caller**, **Tool**, **Verdict**, **Why** and **Acted for**. The row for your call has a **Verdict** of **allowed**.

## Per-person credentials

With **Each user's own**, each person connects their own account with **Connect my account** on the **Servers** tab. The gateway then makes each call with the account of the person the agent is acting for. A call with no person, or for a person who has not connected their account, is denied.

## Detail

- First call, step by step: [Connect an agent to tools](https://authfi.io/docs/quickstart/mcp)
- Every check, credentials and what is recorded: [The MCP gateway](https://authfi.io/docs/agents/mcp-gateway)
