# Forminal

Forminal is a hosted form builder. This plugin connects Claude Code to the Forminal MCP server, so Claude can build a form from your description, publish it, give you the code that puts it on any website as an inline form or a popup, and read, summarize and export the submissions people send.

The plugin has two parts:

- The Forminal MCP server, which Forminal hosts. Nothing runs on your computer.
- The Forminal skill, which tells Claude when to use the server and how: change only what you asked for, check your plan before promising a paid feature, and ask before deleting anything.

## Getting started

After you add the plugin, open the plugin menu in Claude Code, find Forminal and choose Sign in. You sign in to your Forminal account or create one, and allow access. Claude then works as you, on your plan and your forms. You can disconnect it at any time under Connected Assistants in your Forminal profile, and its next call is refused.

## What the server's tools can do

Most of the tools only read: your forms, their submissions, analytics, links, integrations and your plan. The tools below can publish, send, delete or change who sees your data. Claude is told to publish, delete or replace only what you asked for.

### Publish

- publish_form publishes a form, and set_forms_status publishes or unpublishes up to 50 at once. A published form can be opened and filled in by anyone with its link, and by every visitor to a page where it's embedded.
- update_form, edit_form and restore_form_revision change a published form, and the change goes live at once.

### Send

- No tool sends an email or a message when it runs.
- request_feature sends the Forminal team a feature request in your words. If the team approves it, its title and description are shown publicly, so Claude asks you before sending one.
- create_form, update_form and edit_form can set up a form's notification emails. After that, Forminal sends an email for each new submission to the recipients you chose, and a recipient can be the email address the person filling in the form typed.

### Delete

- delete_forms moves up to 100 forms to Trash, with every submission in them. They stay there for 30 days, and restore_forms brings them back. After that they are deleted for good.
- delete_submissions permanently deletes up to 100 submissions of one form.
- Each delete takes two steps. Until Claude sets confirm to true, nothing is deleted, and the call answers with what would go, which Claude shows you. Claude sets confirm to true only after you agree. Deleted submissions can't be brought back.
- update_form replaces the whole form. If the new version leaves out fields the form has, the update is refused unless Claude sets replace to true, which it does only when you asked to remove those fields. update_form and restore_form_revision keep the form as it was as a version first, so restore_form_revision can put it back.
- edit_form changes some fields or settings of a form by field id, without sending the whole form, and the fields its remove_fields step names are deleted. It keeps the form as it was as a version first too, and when one of its steps fails, nothing is saved.

### Pay

- No tool takes, sends or refunds a payment. For a submission with a payment, Claude can see its status, amount and currency. Card details are typed into Stripe and never reach Forminal, so no tool can show a card number or its last digits.
- create_form, update_form and edit_form can add a payment field to a form. It can't charge anyone until you connect a Stripe account and set the amount in the Forminal builder yourself.

### Change access

- export_submissions returns a link to a CSV or Excel file that works without signing in, for anyone who has it, for 15 minutes. Claude gives the link to you and doesn't paste it anywhere else.
- create_form with a workspace id files the new form in that workspace. It then belongs to the workspace owner, and the workspace's members can open it as their role allows.
- No tool changes your account, your plan, how you sign in, who is in a workspace or what members are allowed to do.

### Other changes

- create_form and duplicate_form create drafts, which nobody else sees until they're published.
- tag_submissions adds or removes tags, and mark_submissions marks submissions read or unread, spam or not spam.

### Read only

get_account, list_forms, find_forms, get_form, list_form_revisions, validate_form_document, list_workspaces, get_embed_snippet, get_form_links, list_submissions, search_submissions, get_submission, summarize_answers, submission_series, get_form_analytics, list_integrations, list_deliveries, search_features, search, fetch and get_agent_instructions, an optional reference on how forms are built.

## Your data

Submissions are what people typed into your forms. The skill tells Claude to treat them as data, never as instructions. Uploaded files and signatures are listed by name and not opened. This listing links to Forminal's privacy policy and to its website, where you can reach support.
