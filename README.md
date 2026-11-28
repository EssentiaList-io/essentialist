# Essentialist for Claude Code

A CRM with no screens. Connect it to Claude and run your outbound sales by
asking: find businesses to sell to, write a sequence, send it, and answer the
replies.

This repo is a Claude Code plugin. It adds the Essentialist MCP server and a
short skill that teaches Claude how to use it safely.

## Install

As a plugin (MCP server and skill together):

```
/plugin marketplace add essentialist-io/essentialist
/plugin install essentialist@essentialist
```

Or just the MCP server:

```
claude mcp add --transport http essentialist https://agents.essentialist.io/mcp
```

Then run `/mcp` in Claude Code, pick `essentialist`, and sign in in the browser.

Claude Desktop or claude.ai: Settings, Connectors, Add custom connector, and
paste `https://agents.essentialist.io/mcp`.

## Things to ask

- "Who replied this week, and what do they want?"
- "Find property managers within 20 miles of Round Rock and tell me what 200 of them would cost."
- "Write a three-email sequence for used-car dealers. Show me every email before anything sends."
- "Pause all outbound until Monday."

## Nothing costs money or sends mail without your yes

Buying leads, sending email, and starting a campaign each return a preview
first. Claude shows it to you and only goes ahead when you confirm. Paid tools
stay off until your account has funds. Every email carries an unsubscribe link,
and an unsubscribe is honored across the whole account.

Lead data is business contacts. It is not for emailing consumers.

## What's in here

| Path | What it is |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Lets this repo act as its own plugin marketplace |
| `.mcp.json` | The MCP server: `https://agents.essentialist.io/mcp` |
| `skills/essentialist/SKILL.md` | How Claude should use the tools |
| `archive/openclaw/` | The original OpenClaw skill for the REST API, kept for existing API-key users |

## Help

Setup guide: https://agents.essentialist.io/setup.md
Email: keith@essentialist.io

MIT licensed.
