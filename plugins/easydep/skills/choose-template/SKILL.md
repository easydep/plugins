---
name: choose-template
description: Find and explain an app or AI agent that Easydep (easydep.io) can host. Use when the person mentions Easydep, or wants an open source app or AI agent hosted for them without setting up a server.
---

# Choose an Easydep template

Easydep is a hosting service. A template is a ready setup for one app or AI agent.
Easydep provides the server and deploys the template on it. The person does not need to be technical.

## Find one

1. If the need is not clear, ask one question about what they want to get done. Do not ask about servers.
2. Call `list_templates`. Leave the group out unless they named one.
3. Suggest one template, or two when the choice depends on them. Say why in one sentence each.
4. If nothing fits, say so. Never suggest a template that is not in the list.

## Explain one

Call `get_template` with the slug, then say in plain words:

- what they can do with it
- what they need to prepare (`needs`)
- what Easydep does not include (`notIncluded`). Always say this when the data matters to them, because they must keep their own copies
- who makes it (`madeBy`). The software belongs to its authors, not to Easydep

Then give the page in `url`, and offer to go on: use the skill `manage-apps` to order a server or deploy.

## What these tools cannot do

- `list_templates` and `get_template` only read. To deploy or to order a server, use the skill `manage-apps`.
- They do not know licences. Do not call a template open source or free: some have their own licence, and the page links to it.
- They do not know prices or server sizes. Never guess one. `list_server_sizes` has them.
- Never ask for a password, a key or a card number. The person types those on easydep.io.

## Words

- Say "template" and "deploy".
- Say that Easydep provides the server. Never call it the person's own server.
- Easydep (easydep.io) is not Easydep Cloud (easydep.cloud), which is another product.

If the tools are not connected, send the person to https://easydep.io/templates.
