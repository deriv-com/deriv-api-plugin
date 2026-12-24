# Security

This document describes the trust boundary and network behaviour of the Deriv
API plugin and how to report a vulnerability.

## Trust boundary

The trust boundary runs:

```
your MCP host  ⟷  Deriv-hosted read-only MCP server  ⟷  developers.deriv.com
                                                   ⟷  Deriv account API (account tools only)
```

- **Client to hosted server.** The MCP host connects to the Deriv-hosted MCP
  server over **HTTPS**. The server is declared at the plugin root in both
  `.mcp.json` (read by Cursor and Claude Code) and `mcp.json` (read by an Agent
  Plugins v1 host). Codex reads the root `mcp.json`. The Codex compatibility
  manifest's `mcpServers` field names `./.mcp.json`, but this is a portable
  package, and under [OpenAI's package rules](https://developers.openai.com/plugins/deploy/submission)
  a portable package's root `mcp.json` is what OpenAI discovers; that
  field cannot replace it. That matches what we measured on 2026-10-01 with
  Codex CLI 0.159.2. Both files name the same server at the same URL. The
  documentation tools need no sign-in. The account tools (`account_whoami`,
  `account_markup_statistics`) ask you to sign in with Deriv, as the next item
  describes. Account-tool sign-in works through the plugin in Claude Code only.
  In Cursor, add the server by hand. After sign-in, your MCP host adds the access token to every
  request it sends to the hosted server on that connection, including the
  documentation tools. The server asks for sign-in only when an account tool
  is called, and it uses the token only for the account tools. It does not
  store, log or send the token to analytics.
  The plugin does not collect API tokens and ships no secret: your
  MCP host keeps the tokens, and the plugin stores none. It asks you to
  configure nothing. There are no user Deriv credentials in this plugin.
  The hosted server's own deployment secrets are never part of the plugin.
  `.mcp.json` records the expected initialize `serverInfo.name`
  (`deriv-api`). Cursor, Claude Code, and Codex still connect because
  they do not enforce that field. Deriv checks a captured initialize
  against it before promoting a release; no host enforces it. A
  different build that reports the same name still matches.
- **Account sign-in.** The account tools `account_whoami` and
  `account_markup_statistics` read the signed-in account's user info and the
  markup statistics of your account's apps. To use them, your MCP host signs in with Deriv's official public
  client using PKCE, with no client secret, and asks for the scopes
  `application_read` and `offline_access`. You sign in on Deriv's own page. The
  hosted server accepts only OAuth access tokens, refuses personal access
  tokens, and stores no token. Your MCP host keeps the tokens, and the plugin
  stores none.
- **Hosted server to Deriv docs.** The documentation tools fetch from a
  **single approved origin**, `developers.deriv.com`, and no other. They read
  public documentation and schemas only.
- **Hosted server to the Deriv account API.** For the account tools only, the
  hosted server sends the user's access token to the Deriv account API:
  `auth.deriv.com` for user info and `api.derivws.com` for the markup statistics of your account's apps.
  It sends the token to no other origin and follows no redirect.

The hosted server is **read-only**: no tool writes or places a trade. The
documentation tools search endpoints, read schemas, fields, and worked
examples, validate payloads, and serve task-based guidance; the account tools
only read.

The plugin does not collect, store, or send the user's Deriv account credentials.
Tool-call arguments, including a `validate_payload` body, reach the hosted
server, so keep API tokens and other secrets out of tool-call arguments.
If your own application authenticates to Deriv — for example via OAuth — that is
your application's concern.

## Failure modes

The server is designed not to improvise an answer when it cannot fetch fresh
data. There are two failure modes:

- **Docs source unreachable.** If `developers.deriv.com` cannot be reached, the
  server returns cached content **labelled with its age**, or — when there is no
  cache to fall back on — an explicit error telling the agent not to answer from
  prior knowledge.
- **Hosted server unreachable.** If the Deriv-hosted MCP server itself is down,
  your MCP host reports the MCP as disconnected and no Deriv tool is available.
  Follow the bundled skill files shipped with the plugin instead of guessing;
  those files are read locally when MCP is down. Do not invent fields that are
  not in those files.

Every successful answer carries a `_source` freshness label so the agent can
tell how current the underlying documentation is.

## Reporting a vulnerability

If you believe you have found a security issue, please report it privately to
**api-support@deriv.com** (Slack **`@deriv_api_v2_team`**), rather than
opening a public issue. Include enough detail to reproduce the problem and,
where relevant, the potential impact. The team will acknowledge the report
and follow up on a fix.

> Note: `mcp-api.deriv.com` is the hosted Deriv API MCP server this plugin points at.
