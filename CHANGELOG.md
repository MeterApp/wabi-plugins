# Changelog

## 0.7.2 (2026-12-31)

- The plugin uses one connection, the signed-in AgentTexts server. The separate
  prices-only server is gone from it; `get_pricing` works once you are signed in.
- Skills use the connected tools only. They no longer tell an agent to run a
  package, add a server by command or create an API key; `wabi-setup` covers
  sign-in, and scripts and CI are in the docs.
- The README says what the plugin sends and where.
- `wabi-agents` covers the 24-hour demo and iMessage groups.

## 0.7.1 (2026-12-27)

- Restored the Claude plugin’s display name to Wabi to match its live directory
  listing. The install name (`wabi`), skills, MCP servers and sign-in are unchanged.

## 0.7.0 (2026-12-24)

- The product is now called AgentTexts (it was Wabi). The plugin and its skills
  keep their install names (`wabi`, `wabi-*`), and the MCP servers keep their
  addresses. No sign-in change.

## 0.6.0 (2026-12-24)

- `create_inbox` gives an agent its own WhatsApp inbox in one call: simulated
  at once, or a real number on the business's own accounts (`wabi`,
  `wabi-connect`). Buying a number needs a person's approval. No sign-in
  change.

## 0.5.7 (2026-11-11)

- `wabi-agents` covers the knowledge base behind voice and text assistants:
  documents pushed by a build (`sync_knowledge_documents`), hand-written FAQ
  entries (`upsert_knowledge_entry`, `list_knowledge_entries`,
  `delete_knowledge_entry`), `search_knowledge` with `mode`, `audience` and
  `locale`, and `list_knowledge_misses`. No sign-in change.
- `wabi-webhooks` covers WhatsApp calls: the `call.incoming`, `call.accepted`
  and `call.ended` events, enabling calling on a number, answering with
  `accept_call`, and trying it on the sandbox with `simulate_inbound_call`.
- Skills say "include" or "set" a field instead of "pass" one, which the
  directory's scan read as a password-manager command, and the `wabi-agents`
  description is quoted YAML. No sign-in change.

## 0.5.6 (2026-11-08)

- `wabi-messaging` no longer describes third-party providers' details: channels
  are connected in the dashboard. `wabi-setup` opens with how the plugin signs
  in and says the plugin never uses an API key. No tool or sign-in change.

## 0.5.5 (2026-11-08)

- The plugin ships only file types the Claude plugin directory accepts: the SVG logo
  is gone, and Codex and Cursor show the PNG logo instead. No tool, skill or
  sign-in change.

## 0.5.4 (2026-11-06)

- Claude manifest no longer lists servers itself (they come from `.mcp.json`),
  no integration header, and the skills send people to the dashboard for any
  secret instead of carrying it through the conversation.
- The optional key setting from 0.5.3 is gone: the host signs you in with your
  browser.

## 0.5.3 (2026-11-05)

- Claude Code: an optional key setting came back for machines without a browser
  (removed again in 0.5.4).
- The Claude manifest sets `privacyPolicyUrl`, `termsOfServiceUrl` and
  `supportUrl` again: the directory listing reads them.

## 0.5.2 (2026-11-05)

- Claude Code: the optional key setting is gone; the Wabi MCP server signs in
  through the browser (`/mcp`), as in Codex and Cursor.
- The Claude manifest drops `privacyPolicyUrl`, `termsOfServiceUrl` and
  `supportUrl`.

## 0.5.1 (2026-11-04)

- The plugin ships no scripts: the repository validator moved out of the
  plugin into the source repository's tooling, so an install contains only
  skills, manifests and docs. No change to the skills or the MCP servers.

## 0.5.0 (2026-10-27)

- `wabi-agents`: external handlers ("bring your own agent": a version's
  `handler` names the HTTPS endpoint that answers each turn, signed requests,
  handoff, deferred and end-of-session semantics) and deployments on iMessage
  and SMS channels (`deploy_agent` / `undeploy_agent` with `channel_id`).

## 0.4.0 (2026-10-24)

- New skills: `wabi-agents` (build, test, version and deploy an AI support
  agent, session explorer and metrics) and `wabi-audit` (conversation
  intelligence, support metrics and Meta cost review).

## 0.3.0 (2026-10-24)

- New skills: `wabi-inbox` (work and set up the team inbox, contacts, consent,
  segments and campaigns), `wabi-templates` (create, translate, validate,
  submit and analyze templates, templates as code) and `wabi-webhooks`
  (signed customer webhooks, verification, delivery log and replays).

## 0.2.0 (2026-10-24)

- New skills: `wabi-connect` (connect your own WhatsApp Business Account and
  number, health checks) and `wabi-messaging` (send messages, templates, Flows
  and bulk sends with Meta's safeguards, follow delivery, estimate cost).
- `wabi-billing` now covers usage forecasts, Meta's per-message fees (estimates,
  reconciled actuals, rates by country) and spend budgets.

## 0.1.0 (2026-10-23)

- First release: the `wabi`, `wabi-setup` and `wabi-billing` skills and the
  hosted Wabi MCP servers (account and catalog).
