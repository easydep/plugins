# Easydep

Find an app or AI agent for what you want to do. Easydep is a hosting service: it
provides the server and deploys a template on it. A template is a ready setup for one app or AI agent.
You do not need to be technical.

## What it does

- Finds templates that fit what you describe, or that can replace a paid tool
- Explains one template: what it does, what to prepare and what is not included
- Links to the page of the template on easydep.io

It only reads public information. It does not need an account, and it cannot deploy, order, change
or delete anything.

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
- "Show me the AI agents I can run with Easydep."

## Your data

- The plugin has no code of its own. It holds an address, https://easydep.io/mcp, and written
  instructions for the assistant.
- Easydep receives which template or group the assistant asks for, and the IP address the request
  comes from. It does not receive your conversation.

The software in each template belongs to its own authors, and Easydep is not affiliated with them.
Easydep is owned and operated by Confera, LLC.

Privacy: https://easydep.io/privacy. Terms: https://easydep.io/terms. Help: support@easydep.io.
