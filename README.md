# OrangeHRM Starter plugin for Claude

Ask Claude questions about the HR data in your own OrangeHRM Starter instance: leave
balances and requests, who is on leave, attendance records, timesheets, employee
details and reporting lines.

The plugin adds skills that teach Claude how OrangeHRM data is organised, and
connects Claude Code to the MCP server built into your instance.

- **Read-only.** Nothing can be created, changed, approved or deleted.
- **Your permissions apply.** Every request runs as the person who signed in and
  returns only what that person can see in OrangeHRM.
- **Your data stays on your instance.** OrangeHRM Starter is self-hosted. The plugin
  connects to the address you give it and to nothing else.

## Requirements

- OrangeHRM Starter 5.10 or later, served over HTTPS, with MCP switched on under
  **Admin > Configuration > MCP Configuration**.
- An OAuth client registered for Claude by your OrangeHRM administrator (see below).

## Install in Claude Code

```text
/plugin marketplace add Sharukap/orangehrm-os-mcp
/plugin install orangehrm-starter@orangehrm
```

Claude Code asks for two values:

| Setting | Value |
|---|---|
| OrangeHRM MCP URL | Your instance address up to and including `/index.php`, then `/api/mcp`. Example: `https://hr.example.com/web/index.php/api/mcp` |
| OAuth client ID | The client ID your administrator gives you |

Then run `/mcp`, choose `orangehrm` and sign in to OrangeHRM as yourself. To change
the values later, run `/plugin configure orangehrm-starter`.

## For the OrangeHRM administrator

Register one OAuth client per Claude product under
**Admin > Configuration > Register OAuth Client**, with **Confidential** off and
**AI assistant** on.

| Product | Redirect URI |
|---|---|
| Claude Code | `http://localhost:38080/callback` |
| Claude on the web, desktop and Cowork | `https://claude.ai/api/mcp/auth_callback` |

Give the client ID to the people who will connect. Then choose which roles and which
tools are allowed on the MCP Configuration screen.

## Claude on the web, desktop and Cowork

The skills load there, but the bundled server entry is used by Claude Code only. Add
your instance as a custom connector with the same MCP URL, and sign in. The instance
must be reachable from the public internet. The `setup` skill walks through it: ask
Claude "how do I connect OrangeHRM?".

## Skills

| Skill | Use |
|---|---|
| `setup` | Connecting an instance and fixing sign-in errors |
| `hr-data` | Rules for every question: identity, permissions, IDs, dates |
| `leave` | Balances, requests, who is on leave, holidays |
| `attendance-and-time` | Punch records, hours worked, timesheets, projects |
| `people` | Finding employees, job details, reporting lines |

## Try it

- "Who am I in OrangeHRM?"
- "How much annual leave do I have left?"
- "Who in my team is on leave next week?"
- "Show my timesheet for this week."
- "Who reports to me?"

## Licence

GPL-3.0-or-later, the same as OrangeHRM Starter.
