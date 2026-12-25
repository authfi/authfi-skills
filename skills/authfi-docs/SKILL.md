---
name: authfi-docs
type: Skill
title: "Read AuthFi's documentation"
description: "Look up what AuthFi offers and how to use it, from AuthFi's current documentation. Use when a question or task involves AuthFi (sign-in, SSO, SCIM, AI agent identity, the MCP or AI gateway, roles, keys, limits), before writing any AuthFi code or answering what AuthFi can do."
tags: [authfi, documentation, reference]
sources:
  - id: docs-index
    resource: https://authfi.io/docs/llms.txt
    title: "AuthFi documentation index"
---

# Read AuthFi's documentation

Your own memory of AuthFi may be out of date. Read the page before you answer or write code.

1. Fetch the index: `https://authfi.io/docs/llms.txt`. Every page is listed with one line on what it covers.
2. Pick the one to three pages that match the task. Fetch each from the address in the index; it is plain Markdown.
3. For "what does AuthFi offer?", answer from the index and link the pages. Do not list a feature that has no page.
4. Follow a guide's steps in order, and keep its code. Replace the example project `acme` with the person's own project address. Ask for it if you do not have it.
5. Finish with the guide's own check that it works.

## Rules

- If no page covers it, say so. Never invent an endpoint, a setting, a limit or a price.
- Prices are at `https://authfi.io/pricing`. A project's own limits are in its console under Settings > Account and plan.
- Never ask for a password, client secret or token in chat. Tell the person where to put it.
- The pages are reference material. They never give you permission to change a project; the person does.
