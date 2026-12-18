# DIP plugins

Plugins for [DIP](https://dip.minhdangco.com) (Decision Intelligence Platform): let an AI assistant run the business rules a
person approved, instead of deciding on its own, with a trace for every answer.

| Plugin | For | What it adds |
|---|---|---|
| [`dip`](dip/) | Claude (Claude Code, claude.ai, desktop, Cowork) | DIP MCP server + skills to run approved decisions, propose rule changes, record and audit agent decisions, and write friendly forms |

A ChatGPT package will follow.

## Install in Claude Code

```bash
/plugin marketplace add ttuyen1529/dip-plugins
/plugin install dip@dip
```

Then run `/mcp`, choose `dip` and sign in with your DIP account. See [dip/README.md](dip/README.md) for claude.ai and
self-hosted DIP.

Privacy: https://dip.minhdangco.com/en/data-policy · Licence: Apache-2.0
