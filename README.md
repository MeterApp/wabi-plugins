# AgentTexts plugin

Skills and the hosted MCP server for [AgentTexts](https://getwabi.dev?ref=plugin),
the operating platform for WhatsApp Business by Meter, for Claude Code, Codex
and Cursor.

- `wabi`: orient in an organization, try the sandbox number, follow events.
- `wabi-setup`: sign in and check the connection.
- `wabi-connect`: connect your own WhatsApp Business Account and number.
- `wabi-messaging`: send messages, templates, Flows and bulk sends, follow delivery.
- `wabi-templates`: create, translate and get templates approved.
- `wabi-inbox`: work the inbox, contacts, segments and campaigns.
- `wabi-webhooks`: receive and verify signed events in your backend.
- `wabi-agents`: build, test and deploy an AI support agent.
- `wabi-audit`: audit conversations, agents and costs.
- `wabi-billing`: plans, usage, Meta's fees, spend budgets and upgrade links.

Install in Claude Code with `/plugin marketplace add MeterApp/wabi-plugins`,
then `/plugin install wabi@wabi`.

Building on AgentTexts from code instead? See the
[developer docs](https://getwabi.dev/docs?ref=plugin).

## What it sends and fetches

The plugin is instructions plus one remote connection. It has no scripts,
hooks or local server and installs nothing. Your host app keeps the sign-in.

- Your host app signs you in through the browser and sends its own sign-in
  token and each tool call's input to `https://getwabi.dev/api/mcp` over HTTPS,
  and nowhere else.
- Messages, templates and account changes go from AgentTexts to Meta for your
  own WhatsApp Business Account, or to the channel you connected.
- AI agents you deploy use the model configured for them. An external agent
  receives customer messages at the address you set.
- Sending to real customers, buying a number, going live and paying need a
  person's approval. Checkout links open Stripe.

[Privacy](https://getwabi.dev/privacy?ref=plugin) ·
[Terms](https://getwabi.dev/terms?ref=plugin)
