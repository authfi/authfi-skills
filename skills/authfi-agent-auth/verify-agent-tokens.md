---
type: Howto
title: "Check agent tokens and the record"
description: "Verify an AI agent's access token, read who is calling, check the action a transaction token is bound to, and verify the audit record of what an agent did."
tags: [authfi, ai-agent, jwt, eddsa, audience, verification, audit]
sources:
  - id: reference-tokens
    resource: https://authfi.io/docs/reference/tokens
    title: "Tokens and claims"
  - id: agents-how-it-works
    resource: https://authfi.io/docs/agents/how-it-works
    title: "How agent sign-in works"
  - id: agents-verify
    resource: https://authfi.io/docs/agents/verify
    title: "Verify what an agent did"
---

# Check agent tokens and the record

A service that receives an agent token verifies it itself, without calling AuthFI. Use a JWT library that supports `EdDSA`.

## Verify the access token

| Check | Expect |
| --- | --- |
| Signature | Verifies with the key named by `kid`, from the project's `/.well-known/jwks.json` |
| `alg` | `EdDSA` |
| `typ` | `at+jwt` |
| `iss` | The project's issuer |
| `aud` | The door or service the token is for. A token for the gateway names `https://<project>.authfi.io/gateway/mcp` or `https://<project>.authfi.io/gateway/llm`. |
| `exp` | In the future |

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const keys = createRemoteJWKSet(new URL("https://acme.authfi.io/.well-known/jwks.json"));

export async function verifyAgent(token, audience) {
  const { payload } = await jwtVerify(token, keys, {
    issuer: "https://acme.authfi.io",
    audience,
    algorithms: ["EdDSA"],
    typ: "at+jwt",
  });
  return payload;
}
```

An agent names a gateway door in `resource`, and naming any other target returns `invalid_target`. A token bound to the instance's key is sent as `Authorization: DPoP <token>` with a proof of that key; check the proof as RFC 9449 describes.

## Read who is calling

| Claim | Tells you |
| --- | --- |
| `client_id` | The agent, always. `agt_…` |
| `sub` | The agent, or the person it is acting for |
| `act.sub` | Present when the agent acts for a person: the agent, as `agent:agt_…` |
| `agent_type` | `delegated` or `autonomous` |
| `capabilities` | The names of what the agent was granted |

Record `client_id` with everything the agent does.

## Check a transaction token

For a sensitive action, require a transaction token as well as the access token. Check the signature, `iss`, `aud` and `exp` as above, `typ` is `txn_token+jwt`, and `sub` is the same agent. Then compare `azd.action`, `azd.resource` and `azd.context` with the request in front of you. Reject the request if anything differs.

## When an agent is revoked

A service that checks only the signature accepts the token until it expires, at most 15 minutes later. To reject it sooner, receive revocation events. See [revocation.md](revocation.md).

## Verify what an agent did

Every call an agent makes through the gateway is on the audit record, and the gateway signs a receipt for each decision. A person opens **Logs** in the console and selects **Download proof** in the banner. The verifier holds no secret and makes no network call.

```bash
go install github.com/authfi/audit-verify/cmd/authfi-audit-verify@latest
authfi-audit-verify --bundle proof.json
```

It exits `0` when the record is intact, `1` when it fails and `2` when it could not run. Pass `--root` with AuthFI's root certificate to also prove who holds the signing key, and `--heads` with heads you saved yourself.

## Detail

[Tokens and claims](https://authfi.io/docs/reference/tokens) and [Verify what an agent did](https://authfi.io/docs/agents/verify)
