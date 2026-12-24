# Privacy

The Deriv API plugin is provided by Deriv. [Deriv's Privacy Policy](https://deriv.com/privacy-policy)
applies to personal data processed through the plugin. It describes the categories of data Deriv
collects, why, who receives it, how long it is kept, and your rights. This page summarises what
applies to the plugin.

## What the plugin processes

When your AI assistant calls one of the plugin's tools, the request goes to the Deriv-hosted MCP
server the plugin declares. Deriv may process:

- **Tool inputs:** the tool name and its arguments, such as search terms, endpoint names and field
  paths, and for `validate_payload`, the JSON payload the agent asked to validate.
- **Technical data:** such as the client IP address, user agent, and request times.
- **Usage data:** such as which tools were called, how long they took, and whether they failed.
- **Account tool calls:** sign-in works through the plugin in Claude Code only.
  In Cursor, add the server by hand. The documentation tools need no sign-in. When you sign in, your MCP host gets an
  OAuth access token. After
  sign-in, your MCP host adds the access token to every request it sends to the hosted server on
  that connection, including the documentation tools. The server asks for sign-in only when an
  account tool is called, and it uses the token only for the account tools. It reads your
  account's user info (`account_whoami`) or the markup statistics of your account's apps
  (`account_markup_statistics`) from Deriv and returns them. The server does not store,
  log or send the token to analytics.

Some of this information may be kept in service logs and analytics records.

The plugin also ships skill files that your assistant reads from your own machine. Reading them
sends nothing to Deriv. When the hosted server is unavailable, those skills may direct your
assistant to Deriv's public documentation at developers.deriv.com.

## Account sign-in

The documentation tools need no sign-in. The account tools (`account_whoami` and
`account_markup_statistics`) ask you to sign in with Deriv, on Deriv's own page. Once you sign in,
they read your account's user info and the markup statistics of your account's apps, with the
scopes `application_read` and `offline_access`. Your MCP host keeps the tokens, and the plugin stores
none. After sign-in, your MCP host adds the access token to every request it sends to the
hosted server on that connection, including the documentation tools. The server asks for sign-in
only when an account tool is called, and it uses the token only for the account tools.

Your MCP host also keeps a refresh token, so it can get a new access token without a new sign-in.
The plugin and the hosted server never see the refresh token. In Claude Code, run `/mcp`, select
the `deriv` server, and clear its authentication to sign out.

## How it is used and shared

Deriv uses this data to answer tool requests, to operate and secure the service, to fix problems, and
to understand and improve how the plugin is used. It may be processed by Deriv's hosting, network,
security, and analytics providers, and within the Deriv group, as described in the Privacy Policy.

## Retention and your choices

How long data is kept, and the rights you have, are set out in Deriv's Privacy Policy. You can stop
the plugin sending requests at any time by disabling or uninstalling it.

## Credentials

The plugin does not ask for your Deriv account credentials or API tokens. Do not include credentials
or other personal data in tool inputs.

## Your AI host

Your AI host (for example ChatGPT, Codex, Claude Code, or Cursor) may collect its own data about tool
use under its own privacy terms, independent of this plugin.

## Contact

For privacy questions or requests, contact Deriv's Data Protection Officer at dpo@deriv.com.
