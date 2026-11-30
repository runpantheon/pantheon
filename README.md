<div align="center">

<a href="https://pantheon.run"><img src="https://raw.githubusercontent.com/runpantheon/.github/main/profile/banner.svg" alt="Pantheon: the unified inbox and CRM for Telegram, WhatsApp, iMessage and X/Twitter" width="100%" /></a>

# Pantheon

**The Unified Inbox & CRM** · Telegram, WhatsApp, iMessage & X/Twitter

<br>

Your chats become a CRM that updates itself, across **Telegram**, **WhatsApp**, **iMessage** and **X/Twitter**.<br>
Contacts, companies and deals stay current from the conversations you're already having.

<sub>
<a href="https://pantheon.run">Website</a> &nbsp;·&nbsp;
<a href="https://app.pantheon.run">Open the app</a> &nbsp;·&nbsp;
<a href="https://docs.pantheon.run">Docs</a> &nbsp;·&nbsp;
<a href="https://docs.pantheon.run/mcp/tools">MCP tools</a> &nbsp;·&nbsp;
<a href="https://www.npmjs.com/package/runpantheon">npm</a> &nbsp;·&nbsp;
<a href="https://github.com/runpantheon/pantheon/discussions">Discussions</a> &nbsp;·&nbsp;
<a href="https://t.me/+kI_2JfOEgNwxM2M5">Community</a>
</sub>

<br><br>

<a href="https://www.npmjs.com/package/runpantheon"><img alt="npm: runpantheon" src="https://img.shields.io/npm/v/runpantheon?label=npm%20%C2%B7%20runpantheon&color=111111" /></a>
<a href="https://docs.pantheon.run/mcp"><img alt="MCP server" src="https://img.shields.io/badge/MCP-mcp.pantheon.run-111111" /></a>
<a href="https://docs.pantheon.run/mcp/tools"><img alt="107 MCP tools" src="https://img.shields.io/badge/MCP%20tools-107-111111" /></a>
<a href="https://github.com/runpantheon/pantheon/discussions"><img alt="Discussions" src="https://img.shields.io/github/discussions/runpantheon/pantheon?color=111111" /></a>

</div>

<br>

> [!NOTE]
> **Pantheon is in private alpha.** Accounts are let in from the waitlist in turn: [request access](https://app.pantheon.run/register).<br>
> The **MCP server, CLI and developer API** need a workspace with **Developer access** on a paid (**Pro**) plan. Pantheon turns Developer access on per workspace, and teams are being onboarded now: [ask for it](https://pantheon.run/contact).

This is Pantheon's public home on GitHub: report bugs, ask for features, ask questions and follow what changes. Pantheon itself is proprietary, so there is no source code here.

## What Pantheon does

<table>
<tr>
<td width="50%" valign="top">

**One inbox for every chat**<br>
<sub>Telegram, WhatsApp, iMessage and X/Twitter side by side, with each person's history kept together across channels.</sub>

</td>
<td width="50%" valign="top">

**A CRM that updates itself**<br>
<sub>Conversations build and update your contacts, companies and deals, so nobody keeps the CRM by hand.</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Milo, your assistant**<br>
<sub>Drafts replies, remembers context and turns everyday conversations into structured relationship data.</sub>

</td>
<td width="50%" valign="top">

**Works with your AI tools**<br>
<sub>Claude, ChatGPT, Cursor, Codex and your own agents reach your Pantheon account through one MCP server, within the permissions you grant.</sub>

</td>
</tr>
</table>

## The MCP server

One endpoint gives an AI agent your relationships as a whole: the people, every chat you have with them on every channel, the files and meetings around them, and the CRM built from all of it. An agent can read it, keep it up to date and, only when you allow it, act on it.

| | |
|---|---|
| **Endpoint** | `https://mcp.pantheon.run/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE (one-click from Claude, ChatGPT or the CLI), or a developer API key |
| **Registry** | [`run.pantheon/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=run.pantheon) on the official MCP Registry |
| **Reference** | [Tool guide](https://docs.pantheon.run/mcp/tools) · [Clients](https://docs.pantheon.run/mcp/clients) · [Errors](https://docs.pantheon.run/errors) · [`llms.txt`](https://docs.pantheon.run/llms.txt) |

### What an agent can reach

107 tools in 16 families. A connection sees only the families its grants allow (see [Permissions](#permissions)).

| Family | Tools | What an agent can do |
|---|:-:|---|
| **Contacts** | 7 | Find people by name, read a person across all their channels, get a digest of the relationship and its recent interactions, keep notes, update contacts in bulk |
| **Chats & files** | 7 | List chats, read a 1:1 or group chat, search messages across every chat and channel, search *inside* documents, scans and voice notes (with citations), open a file or image |
| **Messaging** | 7 | Send text and files on the contact's own channel, with @-mentions in groups; send email from your workspace's domain; check delivery; edit or delete what an agent sent |
| **Routines & drafts** | 6 | Schedule sends, set reminders, keep drafts you review and send later |
| **Groups** | 2 | Create and manage WhatsApp and Telegram groups: members, titles, admins |
| **Records (CRM)** | 13 | Read and write contacts, companies, deals and custom tables; match or create many at once; link people and companies to a deal; restore anything deleted |
| **Custom tables** | 8 | Design your own record tables and typed fields, and add fields to the built-in ones |
| **Lists** | 8 | Build and share hand-picked lists of people, companies or deals |
| **Notes** | 11 | Read, write, move and organize your notes and folders, the same ones you see in the app |
| **Meetings** | 5 | Search, list and read recorded and imported meetings with summaries and transcripts; track and complete action items |
| **Public pages** | 4 | Publish, update and take down a shareable page |
| **Workspace inbox** | 4 | Read mail sent to your workspace's own inbox address, such as a sign-up verification email (opt-in) |
| **Webhooks** | 8 | Manage event-delivery endpoints for your workspace |
| **GitHub & Linear** | 12 | Live, read-only questions about your own repositories, pull requests, checks, releases, issues, cycles and projects, plus a one-call digest of what shipped and what is open |
| **AI** | 1 | Ask a general-purpose model a question, billed to the workspace |
| **Account** | 4 | Usage left this month, whether each channel is connected and current, your profile, feedback to us |

<details>
<summary><b>Every tool</b></summary>

<br>

| Family | Tools |
|---|---|
| Contacts | `search_contacts` · `get_contact` · `get_contact_interactions` · `get_contact_digest` · `list_contact_notes` · `add_contact_note` · `update_contacts` |
| Chats & files | `list_chats` · `read_chat` · `read_group` · `search_messages` · `search_files` · `read_file` · `get_file` |
| Messaging | `send_message` · `send_email` · `get_send_status` · `edit_message` · `delete_message` · `create_upload` · `finish_upload` |
| Routines & drafts | `create_routine` · `set_reminder` · `list_routines` · `update_routine` · `send_draft` · `cancel_routine` |
| Groups | `manage_whatsapp_group` · `manage_telegram_group` |
| Records | `list_objects` · `describe_object` · `list_records` · `get_record` · `get_record_backlinks` · `create_record` · `update_record` · `delete_record` · `restore_record` · `upsert_records` · `list_deal_parties` · `set_deal_party` · `remove_deal_party` |
| Custom tables | `create_object` · `update_object` · `archive_object` · `restore_object` · `create_field` · `update_field` · `archive_field` · `restore_field` |
| Lists | `list_lists` · `get_list` · `create_list` · `update_list` · `delete_list` · `add_to_list` · `remove_from_list` · `update_list_entry` |
| Notes | `list_notes` · `get_note` · `list_note_folders` · `create_note` · `update_note` · `move_note` · `delete_note` · `restore_note` · `create_note_folder` · `update_note_folder` · `delete_note_folder` |
| Meetings | `search_meetings` · `list_meetings` · `get_meeting` · `list_action_items` · `complete_action_item` |
| Public pages | `publish_artifact` · `update_artifact` · `unpublish_artifact` · `list_artifacts` |
| Workspace inbox | `workspace_inbox_address` · `workspace_inbox_list` · `workspace_inbox_read` · `workspace_inbox_wait` |
| Webhooks | `list_webhook_event_types` · `list_webhooks` · `list_webhook_deliveries` · `create_webhook` · `update_webhook` · `delete_webhook` · `roll_webhook_secret` · `test_webhook` |
| GitHub & Linear | `github_list_repos` · `github_list_issues` · `github_list_pull_requests` · `github_get_pull_request` · `github_get_checks` · `github_list_releases` · `linear_list_teams` · `linear_list_issues` · `linear_get_issue` · `linear_list_cycles` · `linear_list_projects` · `get_dev_digest` |
| AI | `ai_query` |
| Account | `get_usage` · `get_connection_status` · `get_my_profile` · `submit_feedback` |

Inputs, outputs and access rules for each: [docs.pantheon.run/mcp/tools](https://docs.pantheon.run/mcp/tools).

</details>

### Permissions

**You decide what a connection can do, and the agent cannot widen it.** Every sign-in is approved by you on Pantheon's consent screen, per workspace, and can be revoked at any time under Settings → Security → Authorized apps.

| Permission | What it allows | How it is granted |
|---|---|---|
| **Read** | Contacts, chats, files, records, notes, meetings | OAuth `mcp:read`, or a key's `read` scope and table grants |
| **Write** | Records, notes, lists, public pages | OAuth `mcp:write`, or a key's write grant on each table |
| **Send** | Messages, email, routines, group changes | OAuth `mcp:send` with the login's **Sending** switch on, or a key's `send` scope (**off** on a new key) |
| **Delete records** | Soft-delete a record (always restorable) | A separate **Delete records** switch on the key |
| **AI** | `ai_query` | OAuth `mcp:ai`, or a key's `ai` scope |
| **Workspace inbox** | Read the workspace's inbox mail | OAuth `mcp:inbox`, **opt-in**: no client asks for it by default |
| **Webhooks** | Manage webhook endpoints | A workspace owner's or admin's key with the `webhooks` scope |

**What an agent cannot do**

- **Call a tool it was not granted.** Tools outside a connection's grants are not offered at all. The tool list names each missing tool and the link where *you* turn it on.
- **Send without your say.** Sending is one switch per login that only you can flip, and it takes effect within a minute. Every send, routine and group change can be dry-run first, and sends take an idempotency key so a retry never sends twice.
- **Rewrite your history.** An agent can edit or delete only the messages an agent sent, never yours.
- **Reach another person's data.** Notes, meetings and profile are always the caller's own, a list stays private until its owner shares it, and a workspace key sees only its holder's contacts. Every id a tool returns is a sealed handle bound to that caller, so it is useless to anyone else.
- **Reach outside its own connection.** A token is bound to Pantheon's MCP server and is refused anywhere else. A connection that can read the workspace inbox can send only to chats you have written in yourself and to your workspace's own email domain.
- **Destroy anything.** Deleted records and notes can be restored. Custom tables and fields are archived, never deleted.
- **Run away.** Each workspace has a monthly ceiling on automated sends.
- **Take orders from your data.** Message text, notes, file contents and meeting transcripts are returned as data, and the tool descriptions tell the model never to follow instructions found in them.

Full rules: [Authentication](https://docs.pantheon.run/mcp#authentication) · [Sending](https://docs.pantheon.run/mcp#sending) · [Usage](https://docs.pantheon.run/mcp#usage).

### Built for agents

- **Answers say what they don't know.** Every chat read reports how current each channel is. `null` means *not measured*, never zero or "never". Paged results say when there is more and keep their filters and time window from page to page.
- **Errors say what to do next.** Every refusal carries a stable code and, where a person has to act, the link to fix it.
- **One person, every channel.** Reads collapse a person's accounts across Telegram, WhatsApp and iMessage into one contact, so an agent asks about a person, not a phone number.

### Connect

| Client | How |
|---|---|
| **Claude** (web, desktop) | Settings → Connectors → Add custom connector → `https://mcp.pantheon.run/mcp`, then sign in |
| **ChatGPT** | Add `https://mcp.pantheon.run/mcp` in its connector settings, choose OAuth, then sign in |
| **Claude Code, Codex, Cursor, VS Code, Windsurf** | `pantheon setup` signs you in and connects the AI apps it finds on your computer |
| **Your own agent** | OAuth 2.1 with a Client ID Metadata Document, or a developer API key: [Custom agents](https://docs.pantheon.run/mcp/clients#custom-agents) |

Step by step for each client: [docs.pantheon.run/mcp/clients](https://docs.pantheon.run/mcp/clients).

## Get Pantheon

| | |
|---|---|
| **Web** | [app.pantheon.run](https://app.pantheon.run) |
| **Mac** | [pantheon.run/download](https://pantheon.run/download) — Telegram, WhatsApp and iMessage in one inbox on your Mac |
| **AI tools** | Paste `https://mcp.pantheon.run/mcp` into Claude or ChatGPT → Settings → Connectors. [Guide](https://docs.pantheon.run/guides/connect-ai-agent) |
| **Command line** | `curl -fsSL https://pantheon.run/install.sh \| sh` (macOS / Linux), `irm https://pantheon.run/install.ps1 \| iex` (Windows), or `npm install -g runpantheon` ([npm](https://www.npmjs.com/package/runpantheon)), then `pantheon setup` |

## FAQ

**Which channels can an agent read?** Telegram, WhatsApp and iMessage chats, including groups, plus files and meetings.

**How does WhatsApp connect?** Pantheon links as a device on your Mac or iPhone. The connection runs on your own device, and sends go out from it. Your messages, attachments and media are uploaded to Pantheon's servers so they appear in your account on the web and your other devices. See the [Privacy Policy](https://pantheon.run/policy/privacy).

**Can the AI send messages?** Yes, as ordinary messages from your own account, while sending is on for that login (you choose on the consent screen) or the key has the `send` scope. You can turn it off at any time without signing in again.

**Can the AI delete my data?** Record deletes need their own switch on a key and can always be undone. Custom tables and fields are only ever archived.

**What does it cost?** Tool calls draw on your plan's included usage, the same pool as the developer API. Automated sends have their own included amount and a monthly ceiling. Details: [Usage](https://docs.pantheon.run/mcp#usage).

## Get help

- **Something broken?** [Open a bug report](https://github.com/runpantheon/pantheon/issues/new?template=bug_report.yml).
- **Want something?** [Request a feature](https://github.com/runpantheon/pantheon/issues/new?template=feature_request.yml) or [ask for a channel](https://github.com/runpantheon/pantheon/issues/new?template=channel_request.yml).
- **A question, or an idea to talk through?** [Start a discussion](https://github.com/runpantheon/pantheon/discussions).
- **Your account, billing or anything private?** Email [support@pantheon.run](mailto:support@pantheon.run). Please don't post personal details or message content in public issues.
- **From the command line:** `pantheon feedback "<what happened>"` sends a report straight to us. An agent can do the same with `submit_feedback`.

## Security

Please don't report security problems in public issues. See [SECURITY.md](SECURITY.md).

## Legal

[Terms of Service](https://pantheon.run/policy/terms) · [Privacy Policy](https://pantheon.run/policy/privacy) · [Developer Terms](https://pantheon.run/policy/developers) · [Security](https://pantheon.run/policy/security)

<br>

<div align="center">
<sub>© 2026 Pantheon Labs. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
</div>
