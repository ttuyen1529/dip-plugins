# DIP plugin for Claude

Let Claude run the business rules your team approved in [DIP](https://dip.minhdangco.com) instead of deciding on its own.
Refunds, discounts, credit checks, intake: Claude asks DIP, DIP answers from the locked rule version, and every answer leaves a
trace a person can open.

## What it adds

| Part | What it does |
|---|---|
| MCP server `dip` | `https://dip.minhdangco.com/mcp`, sign-in with your DIP account (OAuth). You get exactly the rights of your account. |
| Skill `run-approved-decision` | Finds the right process, asks only for the input it needs, runs it, reports the outcome DIP returned. |
| Skill `propose-rule-change` | Prepares a rule change and its test impact; a person approves it on the DIP review desk. |
| Skill `record-and-audit` | Sends decision records of agents that run on their own, reads the conformance report and deviations. |
| Skill `build-form` | Writes a friendly question form from a decision's rules; a person publishes it. |
| `/dip:run`, `/dip:propose` | Shortcuts for the two most common tasks. |

Claude can never approve, publish or deploy a rule through this plugin. Those steps stay with a person on the DIP web.

## Install

Claude Code:

```bash
/plugin marketplace add ttuyen1529/dip-plugins
/plugin install dip@dip
```

Then run `/mcp`, choose `dip` and sign in. The plugin signs in with the public client `dip-mcp-local` on callback port 8765.

Claude (web, desktop, Cowork): add the DIP connector from the connector directory, or a custom connector with URL
`https://dip.minhdangco.com/mcp` and OAuth Client ID `dip-mcp-claude` (no secret), then install this plugin for the skills.

Your DIP tenant admin must allow the assistant under **Kết nối AI (MCP)** / **AI connections** in the tenant settings.

Running your own DIP? Change the URL in `.mcp.json` to `https://<your-dip>/mcp`.

## Data

Inputs and results of the processes you run go through the AI provider you chose. DIP masks personal data in results. Privacy:
https://dip.minhdangco.com/en/data-policy

## Licence

Apache-2.0.
