---
name: wabi-setup
description: Check or repair the plugin's connection to AgentTexts — sign in through the browser, sign in again after it expires, and see which organization and role the connection has. Use for "connect AgentTexts", "sign in to AgentTexts", "the AgentTexts tools are missing", "which organization am I in"; do not use for working inside an organization once connected (wabi) or for plans and billing (wabi-billing).
---

# Connect to AgentTexts

The plugin has one connection: the hosted AgentTexts server, which the host
app signs in to through the browser. There is nothing to install and no key to
enter.

1. **Sign in.** The first tool call opens the AgentTexts sign-in in the
   browser. In Claude Code, `/mcp` shows the connection and signs in again if
   needed. Codex and Cursor sign in from their connector settings. The person
   signs in themselves.
2. **Check it.** `get_organization` returns the organization and the caller's
   role. `list_organizations` lists the others the person belongs to.
3. **If tools are missing,** the sign-in has expired or was declined: have the
   person sign in again from the same place, then retry.

For scripts, CI or a backend, the person follows the
[AgentTexts docs](https://getwabi.dev/docs?ref=plugin) themselves. The plugin
does not use API keys: never ask for one or accept one in this conversation.
