---
name: setup
description: Connect Claude to an OrangeHRM Starter instance, or fix a connection that is not working. Use when the OrangeHRM tools are missing or not connected, when the user asks how to set up, install, connect or sign in to OrangeHRM, or when sign-in fails with invalid_client, invalid_scope, access_denied or a redirect mismatch.
---

# Connecting to OrangeHRM

OrangeHRM Starter is self-hosted, so every organisation has its own MCP endpoint and
its own sign-in. Nothing works until this instance is connected. Work out which case
applies, then walk the user through only that case.

## First, check whether it is already connected

Look for OrangeHRM tools such as `rest_get_pim_myself` or `mcp_discover_tools` (their
names may carry a server prefix). If they are present, the connection works: call
`rest_get_pim_myself` to confirm who is signed in and stop here.

## What the user needs

Only the **MCP URL**: the address of the instance up to and including `/index.php`,
followed by `/api/mcp`.

| OrangeHRM is at | MCP URL |
|---|---|
| `https://hr.example.com/` | `https://hr.example.com/web/index.php/api/mcp` |
| `https://example.com/hr/` | `https://example.com/hr/web/index.php/api/mcp` |

The user can read it from their own browser while signed in to OrangeHRM. Do not
guess a URL.

## What the administrator must have done

OrangeHRM Starter 5.10 ships with an OAuth client for each Claude product, so nobody
registers one. The administrator only has to, under
**Admin > Configuration > MCP Configuration**:

1. Turn MCP on.
2. Allow the user's role.

The shipped clients, for reference when something fails:

| Product | Client ID | Redirect URI |
|---|---|---|
| Claude Code (this plugin) | `orangehrm_claude_code` | `http://localhost:38080/callback` |
| Claude on the web, desktop and Cowork | `Orange MCP` | `https://claude.ai/api/mcp/auth_callback` |

## Claude Code

1. Run `/plugin configure orangehrm-starter` and enter the MCP URL.
2. Run `/mcp`, choose the `orangehrm` server and authenticate.
3. A browser opens on the OrangeHRM sign-in. Sign in as yourself and approve.
4. Ask "who am I in OrangeHRM?" to confirm.

Port 38080 must be free on the user's machine during sign-in.

## Claude on the web, desktop or Cowork

This plugin's bundled server entry is not used there, so the instance is added as a
custom connector. The instance must be reachable from the public internet.

1. Individual plans: **Customize > Connectors**. Team and Enterprise: an Owner goes to
   **Organization settings > Connectors**.
2. Add a custom connector named `OrangeHRM` with the MCP URL.
3. Leave authentication on OAuth and give the client ID `Orange MCP`.
4. Connect, sign in to OrangeHRM as yourself, and approve.

## When sign-in fails

| What the user sees | Cause | Fix |
|---|---|---|
| `invalid_client` | The shipped client for this product is missing, disabled or was edited, or the instance is older than 5.10 | The administrator checks the client under Register OAuth Client against the table above, character for character |
| `invalid_scope` | The client is not marked as an AI assistant | The administrator turns on **AI assistant** for that client |
| `access_denied` | MCP is switched off, or the user's role is not allowed | The administrator checks MCP Configuration |
| The browser never returns to Claude Code | Port 38080 is in use | Free the port and try again |
| Connector not detected, or the server cannot be found | The MCP URL is wrong, the instance is not on HTTPS, or a proxy blocks the `/.well-known/` paths | The administrator runs `php bin/console mcp:doctor --host <MCP URL>` on the server |
| Connected, but few or no tools | Tools are switched off, or the user's role does not permit them | Expected. The administrator controls the tool list |

Plain HTTP is refused except on localhost.
