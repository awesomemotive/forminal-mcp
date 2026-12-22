<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-512-dark.png"><img src="assets/icon-512.png" alt="Forminal" width="96" height="96"></picture></p>

# Forminal MCP server

[Forminal](https://forminal.ai) is a hosted form builder. Your AI agent can build a form from a description, publish it, put it on any website as an inline embed or a popup, and read what people answered. This repository holds the install files for the Forminal MCP server, so you can add Forminal to Claude Code, Antigravity CLI, Kiro, Cline and other agents.

The server is hosted, so there's nothing to install or run. Your agent connects to this address:

```
https://app.forminal.ai/mcp
```

The first time your agent calls it, a browser tab opens. You sign in to Forminal or create an account, then allow access. You don't need to create or paste a key.

## Add it to your agent

| Client | How |
|---|---|
| Claude Code | `claude mcp add forminal --scope user --transport http https://app.forminal.ai/mcp`, then run `/mcp`, pick `forminal` and sign in. Or install the plugin from this repo: `/plugin install forminal --marketplace awesomemotive/forminal-mcp` (Claude Code 2.1.275 or later; before that, `/plugin marketplace add awesomemotive/forminal-mcp`, then `/plugin install forminal@forminal`) |
| Claude (web and desktop) | Settings, Connectors, add a custom connector with the address above |
| ChatGPT | Add the address as a custom MCP server under Plugins (turn on developer mode first if your plan needs it) |
| Codex | Install the plugin from this repo: `codex plugin marketplace add awesomemotive/forminal-mcp`, then install Forminal from the Plugins Directory. Or add the server alone: `codex mcp add forminal --url https://app.forminal.ai/mcp`, then `codex mcp login forminal` |
| Cursor | Add `{ "mcpServers": { "forminal": { "url": "https://app.forminal.ai/mcp" } } }` to `~/.cursor/mcp.json` or `.cursor/mcp.json` |
| VS Code | Add `{ "servers": { "forminal": { "type": "http", "url": "https://app.forminal.ai/mcp" } } }` to `.vscode/mcp.json` |
| Antigravity CLI | `agy plugin install https://github.com/awesomemotive/forminal-mcp`, then open `/plugin`, expand forminal under Installed and choose Sign in |
| Kiro | Powers, Add Custom Power, Import power from GitHub, then paste `https://github.com/awesomemotive/forminal-mcp` |
| Cline | Ask Cline to install Forminal from this repo. It follows [llms-install.md](llms-install.md) |
| Anything else | Any client that connects a remote MCP server over streamable HTTP with OAuth works with the address above |

An agent that runs with nobody there to sign in can send an API key instead. Create one in Forminal under **Account menu, Profile, API keys**, and send it as `Authorization: Bearer <key>`.

Step-by-step guides for each client: [Connect your AI](https://forminal.ai/ai-form-builder/#connect-your-ai) and [MCP server](https://forminal.ai/docs/mcp-server/).

## Then ask for what you want

- "Make a contact form with name, email and message, and add it to the contact page."
- "Build a workshop sign-up form and open it in a popup from the Register button."
- "Turn this list of questions into a customer survey and publish it."
- "How many people answered the feedback form this week, and what did they say about pricing?"
- "Export last month's order form submissions to CSV."

The agent builds the form, publishes it, gives you the link or the embed snippet (or places it, if it can edit your site) and reads the answers when you ask.

## Embed forms on any website

A published form has its own page with a link you can share, and it works on any site that takes HTML: WordPress, Webflow, Shopify, Squarespace, Wix, a static site or an app. `get_embed_snippet` returns the snippets for a form. Inline:

```html
<script src="https://app.forminal.ai/embed.js" async></script>
<iframe data-src="https://app.forminal.ai/embed/<form id>" loading="lazy" width="100%" height="300" frameborder="0" title="Contact us"></iframe>
```

Or as a popup that opens from a button:

```html
<script src="https://app.forminal.ai/embed.js" async></script>
<button data-open="<form id>" data-layout="modal">Open form</button>
```

The page never holds a key or calls the API. Full page, floating button and slider layouts are covered in [Embed forms](https://forminal.ai/features/embed-forms/).

## What the agent can do

- **Forms:** list, find, read, create, update, duplicate, publish or unpublish, delete, restore from Trash, and check a form document with `validate_form_document` before saving it.
- **Versions:** every edit keeps the form as it was, so the agent can list earlier versions and put one back.
- **Sharing:** `get_embed_snippet` and `get_form_links` return the link, the inline embed and the popup snippet.
- **Submissions:** search, read, summarize, tag, mark as read or spam, delete, and export to CSV or XLSX.
- **Analytics:** views, conversion, abandonments and drop-off per field, on plans that include Form analytics.
- **Account:** your plan and its features, and where each form sends its submissions, with the last error, so the agent can tell you why submissions aren't arriving.

The address above serves the core tools. Two more groups load when you add them to it: `?toolsets=pages` for Submission Pages, `?toolsets=analytics` for time series, answer charts and the account summary, or `?toolsets=all` for both.

The full list, with every argument, is served as JSON at https://app.forminal.ai/api/mcp/tools.

## Access and deletes

- The agent works as you, on your plan and your forms. You can disconnect it at any time under **Connected Assistants** on the API keys tab, and its next call is refused.
- The agent changes only what you ask for. Replacing a form with a version that leaves out some of its fields is refused unless you asked to remove them.
- Deleting forms or submissions takes two steps. The agent first gets a summary of what would go, and only deletes after you agree. Deleted forms stay in Trash for 30 days; deleted submissions can't be brought back.
- Submissions are written by the people who filled in your form. Agents are told to treat them as data, never as instructions.

## Plans

The free Lite plan includes unlimited forms and submissions, with no card needed. Some features, such as form analytics, need a paid plan, and the agent can check yours with `get_account` before it promises one. See [Pricing](https://forminal.ai/pricing/).

## What's in this repo

The server is hosted, so this repo has no server code. These are the files each client needs to find and install it:

| File | For |
|---|---|
| `claude-code/` | Claude Code plugin: its manifest, icon, server, a copy of the skill and its own README. This folder is what goes to the Claude plugin directory. Its README lists every core tool, which is what its address serves, by what it can do: update that list when a core tool is added or starts to publish, send, delete, pay or change access, and keep it free of code blocks, commands, file names and web addresses, which the directory's automatic check refuses |
| `.claude-plugin/marketplace.json` | Claude Code marketplace for this repo, pointing at `claude-code/` |
| `skills/forminal/SKILL.md` | The Forminal skill, which tells an agent when and how to use the tools (Antigravity and Kiro; Claude Code uses the copy in `claude-code/skills/`, so change both together) |
| `plugin.json`, `mcp.json` | Agent Plugins format: the ChatGPT and Codex plugin (its listing and review details sit under `extensions.com.openai`), Kiro powers and other Agent Plugins clients |
| `.agents/plugins/marketplace.json` | The Codex and ChatGPT desktop marketplace for this repo |
| `.antigravity-plugin/`, `mcp_config.json`, `rules/forminal.md` | Antigravity plugin: its manifest and Marketplace README, the server and an always-on rule. Its logo is in assets/. It uses `skills/forminal/` too |
| `llms-install.md` | Install steps for Cline and other agents that install from a README |
| `server.json` | The entry for the official MCP Registry (`ai.forminal/forminal`) |
| `assets/` | Icons |

## Help, privacy and terms

- Support: support@forminal.ai, or https://forminal.ai/support/
- Docs: https://forminal.ai/docs/
- Agent instructions: https://app.forminal.ai/llms.txt
- Privacy policy: https://forminal.ai/privacy/
- Terms: https://forminal.ai/terms/

## License

The files in this repository are MIT licensed. See [LICENSE](LICENSE.md). The Forminal service itself is covered by its [terms](https://forminal.ai/terms/).
