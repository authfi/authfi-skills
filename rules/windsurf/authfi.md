---
trigger: model_decision
description: "Use when integrating an app, a service or an AI agent with AuthFI: sign-in, tokens, access, agents and the MCP gateway"
---

# AuthFI

This project uses AuthFI for sign-in, access control and AI agent identity. Replace `https://YOUR-PROJECT.authfi.io` below with the project's own address, which is its issuer. Ask the developer for it. Never guess it.

## Rules that apply every time

- Read endpoints from discovery: `<issuer>/.well-known/openid-configuration`. Do not hard-code them. An OpenID Connect library needs only the issuer.
- Find signing keys by `kid` and read the algorithm from the token header and discovery. Never pin one key or one algorithm.
- Use a published library for the standard (OpenID Connect, OAuth 2.0, JWT) before writing protocol code by hand.
- Projects are separate. A token from one project does not verify against another project's keys.
- Give access to groups, not to individual people. An application is open to everyone who can sign in until its first group assignment, and then only to the assigned.
- Never print, log or commit a client secret, a token or a private key.
- Registering an AI agent, minting a secret or changing a sign-in method is the person's step, in the console. Give them the console path and wait.

## Tools and documentation

- The project's tools server is `https://YOUR-PROJECT.authfi.io/gateway/mcp`. When it is connected, read a guided flow (`authfi-guide://flow/<id>`) before proposing a setup change, and run `setup_check` before any write.
- Documentation: https://authfi.io/docs/ . Every page is plain Markdown: add `.md` to its URL. The list of all pages is https://authfi.io/docs/llms.txt .
- Skills with the full task files: https://github.com/authfi/authfi-skills
