# Webex-Messages

Connecting Cursor to Webex messaging, so an agent in Cursor can read, post, search,
and manage messages in Webex spaces.

Cursor has no built-in Webex integration. Its first-party chat integrations are Slack
and Microsoft Teams only. The supported path is Cisco's **Webex Messaging MCP server**,
a remote MCP server that Cursor connects to over HTTP:

```
https://mcp.webexapis.com/mcp/webex-messaging
```

Cisco hosts and operates it. You do not run any server yourself.

## Prerequisites

A Webex organization admin must enable the Messaging MCP server in **Webex Control Hub**
before anyone can connect. Until that is done, connection attempts fail regardless of
how the client is configured. If you are not the admin, ask them to provision it from
the Agentic Apps section of Control Hub.

## Choosing an authentication method

| | WCIT token | OAuth 2.0 |
| --- | --- | --- |
| Setup effort | One click, no integration to register | Register a Webex integration first |
| How scopes are granted | At runtime, per tool call, via MCP elicitation | Up front, in the config |
| Works in Cursor Cloud Agents | No, elicitation needs an interactive user | Yes |
| Best for | Trying it out in the desktop IDE | Shared or automated setups |

Cursor's desktop IDE supports MCP elicitation, so both methods work there. This repo is
configured for OAuth because it survives non-interactive use and keeps the granted scopes
explicit and reviewable.

## Method 1: WCIT token (fastest)

1. Go to Cisco's [Cursor connection page](https://developer.webex.com/mcp/docs/webex-agentic-mcp-servers-cursor).
2. Generate a WCIT (Webex Client Identity Token). It is issued with only the `spark:mcp`
   scope, which is enough to establish the connection.
3. Paste the token into the install widget on that page and click **Install for Cursor**.
   Cursor opens and registers the server.

When a tool needs more than `spark:mcp` — for example `webex-create-message` needs
`spark:messages_write` — the server asks for consent in real time through elicitation and
Cursor prompts you. Treat the token as a credential: it is not tied to a redirect URI, so
anyone holding it can connect as you. Revoke it from the **Manage WCIT Tokens** page in the
developer portal if it leaks.

## Method 2: OAuth 2.0 (what this repo is set up for)

### 1. Register a Webex integration

Create one at [developer.webex.com/my-apps/new/integration](https://developer.webex.com/my-apps/new/integration):

- **Will this integration use a mobile SDK?** No
- **Redirect URI(s):** add all three, so the same integration works from the desktop app,
  from cursor.com, and from Cloud Agents:

```
http://localhost:8787/callback
https://www.cursor.com/agents/mcp/oauth/callback
cursor://anysphere.cursor-mcp/oauth/callback
```

- **Scopes:** select the ones you intend to grant (see below), always including `spark:mcp`.

Copy the **Client ID** and **Client Secret** from the confirmation screen. The secret is
displayed once and cannot be retrieved later.

> Cisco's Cursor page lists only the `cursor://` redirect URI, while Cursor's own MCP
> documentation gives the `localhost` and `cursor.com` URLs. Registering all three avoids a
> redirect-URI mismatch error whichever surface you authenticate from.

### 2. Provide the credentials

```bash
cp .env.example .env
# then fill in WEBEX_MCP_CLIENT_ID and WEBEX_MCP_CLIENT_SECRET
```

`.cursor/mcp.json` reads them through `${env:...}` interpolation, so no secret is ever
committed. Cursor resolves these from its own process environment, and `envFile` is not
supported for remote servers — only for stdio ones. So export them where Cursor will see
them: from your shell profile, or by launching Cursor from a shell that has sourced `.env`.
Restart Cursor after changing the profile, since it inherits the environment at launch.

### 3. Connect

Open **Customize → MCPs** in the Cursor sidebar. The `webex-messaging` server appears from
the committed config; toggle it on and complete the Webex OAuth prompt in the browser. Its
tools should then be listed under **Available Tools** in chat.

## Scopes

`.cursor/mcp.json` requests a deliberately reduced set that covers reading and posting
messages and finding spaces:

```
spark:mcp spark:messages_read spark:messages_write spark:rooms_read
```

Add these only if you need the corresponding tools, since each one widens what an agent can
do without asking you:

| Scope | Unlocks |
| --- | --- |
| `spark:rooms_write` | Create, rename, and **delete** spaces |
| `spark:memberships_read` | Read space membership |
| `spark:memberships_write` | Add, modify, and remove members |
| `spark:webhooks_read` | Read webhooks |
| `spark:webhooks_write` | Create, modify, and delete webhooks |

The full string, if you want every one of the 24 tools:

```
spark:mcp spark:messages_read spark:messages_write spark:rooms_read spark:rooms_write spark:memberships_read spark:memberships_write spark:webhooks_read spark:webhooks_write
```

Scopes are fixed at integration-registration time as well as in the config, so widening
them means editing the integration in the developer portal too.

Note that `spark:messages_write` is not purely additive: it covers `webex-create-message`
but also `webex-delete-message`, which is irreversible. There is no read-only-plus-send
scope. Cursor's [run modes](https://cursor.com/docs/agent/security/run-modes) gate the
destructive calls behind approval, so keep the default Auto-review rather than allowlisting
the Webex tools wholesale.

## Available tools

24 tools, grouped as: **messages** (create, edit, delete, get, search), **spaces**
(create, get, update, delete, search), **memberships** (add, get, update, remove),
**webhooks** (create, get, update, delete), **files** (share, upload, get details,
download), and **threading** (create reply, get thread). Each is documented on the
[Messaging MCP Server page](https://developer.webex.com/mcp/docs/messaging-mcp-server).

Cursor warns when enabled servers expose more than 40 tools total. This server alone uses
24 of that budget, so disable individual tools you do not need — or other servers — if the
agent starts missing tools.

## Using it from Cloud Agents

Because this is an HTTP server, it also works in Cursor Cloud Agents, which support HTTP
and stdio but not SSE. Add it from the MCP dropdown at [cursor.com/agents](https://cursor.com/agents),
or have a team admin add it under **Dashboard → Integrations & MCP**. OAuth is per-user
even for team-level servers, so each person authorizes once against Webex. HTTP servers are
proxied through Cursor's backend, so the credentials never land on the agent's VM.

This is the direction that makes an agent able to *call* Webex. It does not create an
`@Cursor` bot inside a Webex space. For that you would drive it the other way: a Webex
webhook (`webex-create-webhook`) pointed at a small service that calls the
[Cloud Agents API](https://cursor.com/docs/cloud-agent/api/endpoints) or an
[automation webhook trigger](https://cursor.com/docs/cloud-agent/automations), with the
agent replying via `webex-create-message`.

## Troubleshooting

**Connection fails.** Confirm the admin enabled the server in Control Hub — this is the
most common cause. Then verify the server URL.

**401 Unauthorized.** For WCIT, the token is expired or revoked; regenerate it. For OAuth,
the client ID or secret is not reaching Cursor — check that the environment variables are
set in the process that launched Cursor, not just in `.env`.

**Redirect URI mismatch.** The URI Cursor used is not registered on the integration. Add all
three from step 1.

**Tools do not appear.** Validate the JSON, confirm the server is toggled on in
**Customize → MCPs**, and restart Cursor. Then check **MCP Logs** in the Output panel
(`Cmd/Ctrl+Shift+U`) for initialization errors.

**A tool fails with a permission error.** The scope backing it was not granted. Add it to
both the integration and `.cursor/mcp.json`, then re-authorize.

## Security notes

- No credentials are committed. `.cursor/mcp.json` uses `${env:...}` and `.env` is gitignored.
- Grant the narrowest set of scopes that works; several tools are destructive and
  irreversible (`webex-delete-message`, `webex-delete-space`).
- The token or OAuth grant carries *your* Webex identity, so an agent acts as you in every
  space you belong to. Keep approvals on for write operations.
- Rotate the client secret if it is exposed, and revoke unused WCIT tokens.

## References

- [Webex MCP servers overview](https://developer.webex.com/mcp/docs/webex-agentic-mcp-servers)
- [Messaging MCP Server](https://developer.webex.com/mcp/docs/messaging-mcp-server)
- [Cisco's Cursor instructions](https://developer.webex.com/mcp/docs/webex-agentic-mcp-servers-cursor)
- [CiscoDevNet/webex-mcp-official](https://github.com/CiscoDevNet/webex-mcp-official)
- [Cursor MCP documentation](https://cursor.com/docs/mcp)
