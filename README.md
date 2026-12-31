# Easydep

Find an app or AI agent for what you want to do, deploy it and look after it. Easydep is a hosting service: it
provides the server and deploys a template on it. A template is a ready setup for one app or AI agent.
You do not need to be technical.

## What it does

- Finds templates that fit what you describe, or that can replace a paid tool
- Explains one template: what it does, what to prepare and what is not included
- Links to the page of the template on easydep.io

- Shows sizes and prices, and prepares an order for a server. You check it and pay on easydep.io
- Shows what runs, its state and its logs
- Restarts, starts and renames it
- Prepares a deploy, a change of settings, a stop or a delete
- Shows your subscriptions and invoices, and prepares cancelling or resuming one
- Shows your requests, your connected assistants and what they did

Anything that costs money, stops an app or deletes something waits until you say yes on easydep.io. The
assistant never shows or asks for passwords, keys or card details, and it cannot delete your account.

You sign in to Easydep when you connect it.

## Add it

In Claude Code:

```bash
/plugin install easydep --marketplace easydep/plugins
```

In Codex:

```bash
codex plugin marketplace add easydep/plugins
codex plugin add easydep@easydep
```

## Try it

- "Which Easydep template lets my clients book a time with me?"
- "What does the n8n template on Easydep do, and what do I need first?"
- "Is everything I run on Easydep working?"
- "Restart my n8n on Easydep."

## Your data

- The plugin has no code of its own. It holds an address, https://easydep.io/mcp/account, and written
  instructions for the assistant.
- Easydep receives which template or group the assistant asks for, and the IP address the request
  comes from. It does not receive your conversation.
- The assistant sees your subscriptions, your invoices, your servers, what runs on them, their settings without
  passwords and keys, and their logs. Logs can hold private details.
- In Settings, Agents on easydep.io you see what the assistant did for 90 days, and you can disconnect it.

The software in each template belongs to its own authors, and Easydep is not affiliated with them.
Easydep is owned and operated by Confera, LLC.

Privacy: https://easydep.io/privacy. Terms: https://easydep.io/terms. Help: support@easydep.io.
