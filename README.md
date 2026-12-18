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

- OrangeHRM Starter 5.10 or later, served over HTTPS.
- MCP switched on by your OrangeHRM administrator, with your role allowed (see below).

## Install in Claude Code

```text
/plugin marketplace add Sharukap/orangehrm-os-mcp
/plugin install orangehrm-starter@orangehrm
```

Claude Code asks for one value, the **OrangeHRM MCP URL**: your instance address up
to and including `/index.php`, then `/api/mcp`. Example:
`https://hr.example.com/web/index.php/api/mcp`

Then run `/mcp`, choose `orangehrm` and sign in to OrangeHRM as yourself. To change
the URL later, run `/plugin configure orangehrm-starter`. Port 38080 must be free on
your machine during sign-in.

## For the OrangeHRM administrator

OrangeHRM Starter 5.10 ships with an OAuth client for each Claude product, so there
is nothing to register. You can see them under
**Admin > Configuration > Register OAuth Client**:

| Product | Client ID | Redirect URI |
|---|---|---|
| Claude Code | `orangehrm_claude_code` | `http://localhost:38080/callback` |
| Claude on the web, desktop and Cowork | `Orange MCP` | `https://claude.ai/api/mcp/auth_callback` |

What you do:

1. Go to **Admin > Configuration > MCP Configuration** and turn MCP on.
2. Choose which roles may connect an assistant and which tools are allowed.
3. Give people the MCP URL.

To stop one product, disable its client. Do not change the Claude Code client's ID or
redirect URI: this plugin has both built in.

## Claude on the web, desktop and Cowork

The skills load there, but the bundled server entry is used by Claude Code only. Add
your instance as a custom connector with the same MCP URL and the client ID
`Orange MCP`, and sign in. The instance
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
