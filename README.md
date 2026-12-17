<div align="center">

<a href="https://pantheon.run"><img src="https://raw.githubusercontent.com/runpantheon/.github/main/profile/banner.svg" alt="Pantheon: the unified inbox and CRM for Telegram, WhatsApp, iMessage and X/Twitter" width="100%" /></a>

# Pantheon

**The unified inbox and CRM for Telegram, WhatsApp, iMessage and X/Twitter.**

Your chats become a CRM that updates itself. Contacts, companies and deals stay current from the conversations you're already having, and your AI tools can read and act on all of it.

[**Open the app**](https://app.pantheon.run) &nbsp;·&nbsp; [**Download for Mac**](https://pantheon.run/download) &nbsp;·&nbsp; [**Docs**](https://docs.pantheon.run) &nbsp;·&nbsp; [**Pricing**](https://pantheon.run/pricing)

</div>

<p align="center">
  <img src=".github/assets/pantheon-inbox.webp" alt="Pantheon on the Mac: a chat list across Telegram, WhatsApp and iMessage, an open conversation, and the contact's record with their channels, company, tags and deals" width="100%" />
</p>

> [!NOTE]
> **Pantheon is in private alpha.** Accounts are let in from the waitlist in turn: [request access](https://app.pantheon.run/register).
> The **MCP server, CLI, SDK and developer API** need a workspace with **Developer access** on the Pro plan ([pricing](https://pantheon.run/pricing)). Pantheon turns Developer access on per workspace: [ask for it](https://pantheon.run/contact).

This is Pantheon's public home on GitHub: report bugs, ask for features, ask questions and follow what changes. Pantheon itself is proprietary, so there is no source code here.

## Who it's for

People whose work runs through their chats: founders, investors, dealmakers, recruiters and sales teams with hundreds of conversations across Telegram, WhatsApp, iMessage and X. Pantheon keeps one record per person across every channel, so you see the whole relationship in one place, and nobody keeps the CRM by hand.

| | |
|---|---|
| **One inbox for every chat** | Telegram, WhatsApp, iMessage and X/Twitter side by side, with each person's history kept together across channels. |
| **A CRM that updates itself** | Conversations build and update your contacts, companies and deals. |
| **Milo, your assistant** | Drafts replies, remembers context and turns everyday conversations into structured relationship data. |
| **Works with your AI tools** | Claude, ChatGPT, Cursor, Codex and your own agents reach your account through one MCP server, within the permissions you grant. |

## Get started

| | |
|---|---|
| **Web** | [app.pantheon.run](https://app.pantheon.run) |
| **Mac** | [Download for Mac](https://pantheon.run/download): Telegram, WhatsApp and iMessage in one inbox on your Mac |
| **AI tools, no install** | Paste `https://mcp.pantheon.run/mcp` into Claude or ChatGPT → Settings → Connectors |
| **Cursor, VS Code** | [Add to Cursor](https://cursor.com/en/install-mcp?name=pantheon&config=eyJ1cmwiOiJodHRwczovL21jcC5wYW50aGVvbi5ydW4vbWNwIn0%3D) · [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=pantheon&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.pantheon.run%2Fmcp%22%7D) |
| **One command** | Signs you in and connects the AI apps on your computer: |

```sh
curl -fsSL https://pantheon.run/install.sh | sh     # macOS / Linux
irm https://pantheon.run/install.ps1 | iex          # Windows (PowerShell)
npm install -g runpantheon                          # or with npm
```

Step by step: [Quickstart](https://docs.pantheon.run/guides/quickstart) · [Connect an AI app](https://docs.pantheon.run/guides/connect-ai-agent) · [CLI reference](https://docs.pantheon.run/cli)

## The MCP server

One endpoint gives an AI agent your relationships as a whole: the people, every chat you have with them on every channel, the files and meetings around them, and the CRM built from all of it. An agent can read it, keep it up to date and, only when you allow it, act on it.

| | |
|---|---|
| **Endpoint** | `https://mcp.pantheon.run/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with PKCE (one click from Claude, ChatGPT or the CLI), or a developer API key |
| **Registry** | [`run.pantheon/mcp`](https://registry.modelcontextprotocol.io/v0/servers?search=run.pantheon) on the official MCP Registry |
| **Reference** | [Tool guide](https://docs.pantheon.run/mcp/tools) · [Clients](https://docs.pantheon.run/mcp/clients) · [`llms.txt`](https://docs.pantheon.run/llms.txt) |

### What an agent can reach

A connection sees only the tools its grants allow (see [Permissions](#permissions)). Lists, the workspace inbox and GitHub & Linear are turned on per workspace.

| Family | Tools | What an agent can do |
|---|:-:|---|
| **Contacts** | 4 | Find people, read a person across every channel, get a digest of the relationship |
| **Chats** | 4 | List chats, read a 1:1 or group chat, search messages across every chat and channel |
| **Files** | 3 | Search inside documents, scans and voice notes (with citations), open a file |
| **Messaging** | 5 | Send text, files and email from your own account, check delivery, edit or delete what an agent sent |
| **Uploads** | 2 | Upload a file to send or keep |
| **Routines & drafts** | 6 | Schedule sends, set reminders, keep drafts you review and send later |
| **Groups** | 2 | Create and manage WhatsApp and Telegram groups |
| **Records (CRM)** | 18 | Read and write contacts, companies, deals and custom tables, in bulk too; link people to a deal; restore anything deleted |
| **Lists** | 8 | Build and share hand-picked lists of people, companies or deals |
| **Notes & action items** | 13 | Read, write and organise your notes and folders; track and complete action items |
| **Meetings** | 3 | Search and read recorded and imported meetings with summaries and transcripts |
| **Public pages** | 4 | Publish, update and take down a shareable page |
| **Workspace inbox** | 4 | Read mail sent to your workspace's own address (opt-in) |
| **GitHub** | 6 | Read-only questions about your repositories, pull requests, checks and releases |
| **Linear** | 5 | Read-only questions about your issues, cycles and projects |
| **GitHub & Linear digest** | 1 | What shipped and what is open, in one call |
| **Account** | 5 | Usage left, which channels are connected, your profile, AI questions, feedback to us |

<details>
<summary><b>Every tool</b></summary>

| Family | Tools |
|---|---|
| Contacts | `get_contact` · `get_contact_digest` · `get_contact_interactions` · `search_contacts` |
| Chats | `list_chats` · `read_chat` · `read_group` · `search_messages` |
| Files | `get_file` · `read_file` · `search_files` |
| Messaging | `delete_message` · `edit_message` · `get_send_status` · `send_email` · `send_message` |
| Uploads | `create_upload` · `finish_upload` |
| Routines & drafts | `cancel_routine` · `create_routine` · `list_routines` · `send_draft` · `set_reminder` · `update_routine` |
| Groups | `manage_telegram_group` · `manage_whatsapp_group` |
| Records (CRM) | `add_contact_note` · `bulk_update_records` · `create_record` · `delete_record` · `describe_object` · `get_bulk_status` · `get_record` · `get_record_backlinks` · `list_contact_notes` · `list_deal_parties` · `list_objects` · `list_records` · `remove_deal_party` · `restore_record` · `set_deal_party` · `update_contacts` · `update_record` · `upsert_records` |
| Lists | `add_to_list` · `create_list` · `delete_list` · `get_list` · `list_lists` · `remove_from_list` · `update_list` · `update_list_entry` |
| Notes & action items | `complete_action_item` · `create_note` · `create_note_folder` · `delete_note` · `delete_note_folder` · `get_note` · `list_action_items` · `list_note_folders` · `list_notes` · `move_note` · `restore_note` · `update_note` · `update_note_folder` |
| Meetings | `get_meeting` · `list_meetings` · `search_meetings` |
| Public pages | `list_artifacts` · `publish_artifact` · `unpublish_artifact` · `update_artifact` |
| Workspace inbox | `workspace_inbox_address` · `workspace_inbox_list` · `workspace_inbox_read` · `workspace_inbox_wait` |
| GitHub | `github_get_checks` · `github_get_pull_request` · `github_list_issues` · `github_list_pull_requests` · `github_list_releases` · `github_list_repos` |
| Linear | `linear_get_issue` · `linear_list_cycles` · `linear_list_issues` · `linear_list_projects` · `linear_list_teams` |
| GitHub & Linear digest | `get_dev_digest` |
| Account | `ai_query` · `get_connection_status` · `get_my_profile` · `get_usage` · `submit_feedback` |

</details>

Inputs, outputs and access rules for each: [the tool guide](https://docs.pantheon.run/mcp/tools).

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

**What an agent cannot do**

- **Call a tool it was not granted.** Tools outside a connection's grants are not offered at all. The tool list names each missing tool and the link where *you* turn it on.
- **Send without your say.** Sending is one switch per login that only you can flip. Every send, routine and group change can be dry-run first, and sends take an idempotency key so a retry never sends twice.
- **Rewrite your history.** An agent can edit or delete only the messages an agent sent, never yours.
- **Reach another person's data.** Notes, meetings and profile are always the caller's own, and a list stays private until its owner shares it. Every id a tool returns is a sealed handle bound to that caller.
- **Reach outside its own connection.** A token is bound to Pantheon's MCP server and is refused anywhere else.
- **Destroy anything.** Deleted records and notes can be restored.
- **Run away.** Each workspace has a monthly ceiling on automated sends.
- **Take orders from your data.** Message text, notes, file contents and meeting transcripts are returned as data, and the tool descriptions tell the model never to follow instructions found in them.

Full rules: [the MCP server](https://docs.pantheon.run/mcp).

### Connect

| Client | How |
|---|---|
| **Claude** (web, desktop) | Settings → Connectors → Add custom connector → `https://mcp.pantheon.run/mcp`, then sign in |
| **ChatGPT** | Add `https://mcp.pantheon.run/mcp` in its connector settings, choose OAuth, then sign in |
| **Cursor, VS Code** | [Add to Cursor](https://cursor.com/en/install-mcp?name=pantheon&config=eyJ1cmwiOiJodHRwczovL21jcC5wYW50aGVvbi5ydW4vbWNwIn0%3D) · [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=pantheon&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.pantheon.run%2Fmcp%22%7D) |
| **Claude Code, Codex, Windsurf** | The one command above connects them for you |
| **Your own agent** | OAuth 2.1 with a Client ID Metadata Document, or a developer API key: [Custom agents](https://docs.pantheon.run/mcp/clients#custom-agents) |

## The TypeScript SDK

[`@runpantheon/sdk`](https://www.npmjs.com/package/@runpantheon/sdk) is a typed client for the developer API, with retries, idempotency keys and OAuth sign-in for apps other people use. Zero dependencies. Source: [runpantheon/sdk-typescript](https://github.com/runpantheon/sdk-typescript).

```sh
npm install @runpantheon/sdk
```

```ts
import { Pantheon } from '@runpantheon/sdk';

const pantheon = new Pantheon({ apiKey: process.env.PANTHEON_API_KEY! });
const { data } = await pantheon.records.list('contacts', { limit: 25 });
```

Guide: [the SDK](https://docs.pantheon.run/sdk) · [API reference](https://docs.pantheon.run/api-reference) · [API quickstart](https://docs.pantheon.run/guides/getting-started)

## FAQ

**Which channels can an agent read?** Telegram, WhatsApp and iMessage chats, including groups, plus files and meetings.

**How does WhatsApp connect?** Pantheon links as a device on your Mac or iPhone. The connection runs on your own device, and sends go out from it. Your messages, attachments and media are uploaded to Pantheon's servers so they appear in your account on the web and your other devices. See the [Privacy Policy](https://pantheon.run/policy/privacy).

**Can the AI send messages?** Yes, as ordinary messages from your own account, while sending is on for that login (you choose on the consent screen) or the key has the `send` scope. You can turn it off at any time without signing in again.

**Can the AI delete my data?** Record deletes need their own switch on a key and can always be undone.

**What does it cost?** Tool calls draw on your plan's included usage, the same pool as the developer API. Automated sends have their own included amount and a monthly ceiling. Plans: [pricing](https://pantheon.run/pricing).

## Get help

- **Something broken?** [Open a bug report](https://github.com/runpantheon/pantheon/issues/new?template=bug_report.yml).
- **Want something?** [Request a feature](https://github.com/runpantheon/pantheon/issues/new?template=feature_request.yml) or [ask for a channel](https://github.com/runpantheon/pantheon/issues/new?template=channel_request.yml).
- **A question, or an idea to talk through?** [Start a discussion](https://github.com/runpantheon/pantheon/discussions) or join the [community on Telegram](https://t.me/+kI_2JfOEgNwxM2M5).
- **Your account, billing or anything private?** Email [support@pantheon.run](mailto:support@pantheon.run). Please don't post personal details or message content in public issues.
- **From the command line:** `pantheon feedback "<what happened>"` sends a report straight to us. An agent can do the same with `submit_feedback`.

## Follow along

[Website](https://pantheon.run) · [Docs](https://docs.pantheon.run) · [Changelog](https://docs.pantheon.run/changelog) · [X](https://x.com/runpantheon) · [LinkedIn](https://www.linkedin.com/company/runpantheon) · [Telegram](https://t.me/+kI_2JfOEgNwxM2M5) · [npm](https://www.npmjs.com/package/runpantheon)

## Security

Please don't report security problems in public issues. See [SECURITY.md](SECURITY.md).

## Legal

[Terms of Service](https://pantheon.run/policy/terms) · [Privacy Policy](https://pantheon.run/policy/privacy) · [Developer Terms](https://pantheon.run/policy/developers) · [Security](https://pantheon.run/policy/security)

<div align="center">

© 2026 Pantheon Labs. All rights reserved. See [LICENSE](LICENSE).

</div>
