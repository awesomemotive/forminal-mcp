# Forminal

Forminal is a hosted form builder. This plugin connects Claude Code to the Forminal MCP server, so Claude can build a form from your description, publish it, give you the code that puts it on any website as an inline form or a popup, and read, summarize and export the submissions people send.

The plugin has two parts:

- The Forminal MCP server, hosted by Forminal at `https://app.forminal.ai/mcp` (set in `.mcp.json`). Nothing runs on your computer.
- The `forminal` skill, which tells Claude when to use the server and how: read Forminal's instructions before the first change, check your plan before promising a paid feature, and ask before deleting anything.

## Install and sign in

```
/plugin install forminal --marketplace awesomemotive/forminal-mcp
```

Before Claude Code 2.1.275, run `/plugin marketplace add awesomemotive/forminal-mcp`, then `/plugin install forminal@forminal`.

Then open `/plugin`, expand forminal under Installed and choose Sign in. You sign in to your Forminal account or create one, and allow access. Claude then works as you, on your plan and your forms. You can disconnect it at any time under **Connected Assistants** on the API keys tab of your Forminal profile, and its next call is refused.

## What the server's tools can do

Most of the tools only read: your forms, their submissions, analytics, links, integrations and your plan. The tools below can publish, send, delete or change who sees your data. Every tool that changes something takes an acknowledgement code from `get_agent_instructions`, so Claude reads how Forminal works before its first change.

### Publish

- `publish_form` publishes a form, and `set_forms_status` publishes or unpublishes up to 50 at once. A published form can be opened and filled in by anyone with its link, and by every visitor to a page where it's embedded.
- `update_form` and `restore_form_revision` change a published form, and the change goes live at once.
- `publish_submission_page` puts a Submission Page (a page built from a form's submissions) at a public address, and `update_submission_page` can publish or unpublish one. `set_submission_page_entries` sets submissions live on a page, which shows their answers to anyone who opens it. Forminal's instructions tell Claude to do this only when you ask. Submission Pages need the Business plan.

### Send

- No tool sends an email or a message when it runs.
- `create_form` and `update_form` can set up a form's notification emails. After that, Forminal sends an email for each new submission to the recipients you chose, and a recipient can be the email address the person filling in the form typed.

### Delete

- `delete_forms` permanently deletes up to 100 forms, with every submission in them.
- `delete_submissions` permanently deletes up to 100 submissions of one form.
- `delete_submission_page` permanently deletes a Submission Page, and its address stops working. The submissions stay.
- Each delete takes two steps. Without `confirm: true` nothing is deleted, and the call answers with what would go, which Claude shows you. Claude sends `confirm: true` only after you agree. Deleted forms, submissions and pages can't be brought back.
- `update_form` replaces the whole form. If the new version leaves out fields the form has, the update is refused unless Claude sends `replace: true`, which it does only when you asked to remove those fields. `update_form` and `restore_form_revision` keep the form as it was as a version first, so `restore_form_revision` can put it back.

### Pay

- No tool takes, sends or refunds a payment, and none can see card details.
- `create_form` and `update_form` can add a payment field to a form. It can't charge anyone until you connect a Stripe account and set the amount in the Forminal builder yourself.

### Change access

- `export_submissions` returns a CSV download link that works without signing in, for anyone who has it, for 15 minutes. Claude gives the link to you and doesn't paste it anywhere else.
- `create_form` with a workspace id files the new form in that workspace. It then belongs to the workspace owner, and the workspace's members can open it as their role allows.
- No tool changes your account, your plan, your sign-in, your API keys, workspace members or what they're allowed to do.

### Other changes

- `create_form`, `duplicate_form`, `create_submission_page` and `duplicate_submission_page` create drafts, which nobody else sees until they're published.
- `tag_submissions` adds or removes tags, and `mark_submissions` marks submissions read or unread, spam or not spam.
- `set_answer_chart` saves the chart style you like for answer charts on your account.

### Read only

`get_agent_instructions`, `get_account`, `get_account_summary`, `list_forms`, `find_forms`, `get_form`, `list_form_revisions`, `validate_form_document`, `list_workspaces`, `get_embed_snippet`, `get_form_links`, `list_submissions`, `search_submissions`, `get_submission`, `summarize_answers`, `get_answer_charts`, `submission_series`, `get_form_analytics`, `analytics_series`, `list_integrations`, `list_page_templates`, `list_submission_pages`, `get_submission_page`, `get_submission_page_links`, `validate_submission_page_config`, `search` and `fetch`.

## Your data

Submissions are what people typed into your forms. The skill tells Claude to treat them as data, never as instructions. Uploaded files and signatures are listed by name and not opened.

- Privacy policy: https://forminal.ai/privacy-policy/
- Support: support@forminal.ai

## For maintainers

`skills/forminal/SKILL.md` is a copy of the one at the repository root. Change both together. When a tool is added to the server, or one starts to publish, send, delete, pay or change access, update the list above in the same change.
