# OpenBot feature map

What each OpenBot capability is for, which tool or setting controls it, what only the user can do, and the safe default. Bots read this when they design, build or help set up a bot.

How the names were found: tool names from the `openbot.tool_search` catalog and `openbot.tool_describe`; setting ids from `openbot.show_setting` probes (an id opens a card); "server place" and "chat place" are rows that `show_setting` describes in words, with no id or card. Confirmed live on OpenBot 0.85 (December 2026). OpenBot changes often: the live list is `Shared/openbot-conventions/features-inventory.md`, written by the update check. When the two differ, the inventory wins and this map gets fixed in the next update report.

Notation: **Tools** = what a bot calls (through `openbot.tool_call` when not a direct tool). **User only** = what a bot cannot do; show it with `openbot.show_setting <id>` (a card), or describe a server place in words. **Default** = what the conventions use unless a brief says otherwise.

## Bots and their runtime

- **Bots (agents).** Persistent teammates with a profile, workspace, model and settings. Tools: `list_agents`, `read_agent` (profile, model, account, backups, access, Computer Use, notifications, browser profile, skills, routines, MCP servers), `create_agent`, `update_profile`, `update_agents` (same change on several), `delete_agent` (owner approves one card), `interrupt_agent`. User only: Access and Computer Use can only be *widened* by the user. Default: create simply, then set every field explicitly and read it back.
- **Models, accounts, backups.** Tools: `list_models` (providers, account ids and labels, model ids, custom providers), `update_profile` (`providerAccountId`, `model`, `reasoningEffort`, `backupModels` with `automatic` true/false). Settings: `agent.model`, `agent.backup-models`. Server place: Server settings > Providers (connect, disconnect, Custom provider for any OpenAI-compatible API). User only: connecting or disconnecting providers. Default: only the accounts the user chose are connected; backups explicit, same scope, ask-first.
- **New chats.** Setting `agent.starts-new-chats` (user only) lets a bot call `start_new_chat`; `agent.new-chat` starts one by hand. Default: on for every bot.
- **While working.** Setting `agent.busy-message`: queue or steer messages that arrive during work. Default: leave as is.
- **Plan card.** Setting `agent.plan-card`: show the plan before long tasks. Default: off unless the user wants it.
- **Access and folders.** Setting `agent.access` (Workspace only / Full access), `agent.folders`. Tools: `update_profile access=workspace` (narrow only), `add_agent_folders` (owner approves a card). Default: workspace only unless the brief needs more.
- **Local scripts.** Setting `agent.local-scripts` (user only; `read_agent` does not show it): scripts on the server computer may message the bot, run its routines, answer its cards and start a new chat. Default: off; turn on only for a script the brief names.
- **Commit attribution.** Tool `set_commit_co_author`. Default: per the conventions' commit rule.

## Organisation

- **Sections (sidebar folders).** Tools: `list_sections` (up to 3 levels, `parentId`), `create_section` (top level), `rename_section`, `delete_section` (keeps its bots), `assign_agent_section`. User only: nested folders. Default: the folder layout in AGENTS.md.
- **Threads.** Chat place: + (New thread) in the chat header. Parallel conversations with the same bot; share memories, skills and workspace, not chat context.
- **Tasks.** Tools: `start_task`, `message_task`, `close_task`. A bot's own parallel conversation for an independent part; its report returns to the chat. No Computer Use in a task.
- **Workflows.** Tools: `list_workflows`, `read_workflow`, `edit_workflow`, `run_workflow`, `read_workflow_runs`. A canvas of steps (agent, LLM, condition, approval, output) with schedule, webhook or chat-app triggers. Only a person-started turn changes or runs one. Default: a routine for one bot's job; a workflow only for multi-step graphs the user wants to see.

## Skills, memory and history

- **Skills.** Tools: `create_skill` (from a folder in the bot's own workspace, when the user asks), `revise_skill`, `list_local_skills`, `read_local_skill`, `install_local_skill`, `set_skill_enabled`, `uninstall_skill`. Default: procedures in skills, facts in files.
- **Memory.** Tools: `remember`, `search_memories`, `list_memories`, `forget_memory`, `set_memory_inclusion` (essential vs searchable). Settings: `agent.memories` (view and edit), `agent.builtin-memory` (turn off to use only a connected memory app). Default: on; lasting rules go in instructions, not memory.
- **History.** Tools: `history_search`, `history_read`. Use before asking the user to repeat something.

## Schedules and events

- **Routines.** Tools: `list_routines`, `create_routine`, `update_routine`, `delete_routine`, `test_routine`, `routine_no_update` (quiet run), `routine_report_failure`. Routine chains: `list_routine_flows`, `connect_routine_agents`, `disconnect_routine_agents`. Setting `agent.routines`. Each run is a fresh session: the instruction must stand alone. Default: user's timezone; quiet runs report nothing.
- **Webhooks.** Tools: `create_webhook_routine`, `update_webhook_routine`. Only a person's message can create one. User only: the signing secret (Routines settings); a bot never asks for or stores it. Default: webhook instead of polling when the other system can send events.
- **Waits.** Tools: `await_event` (woken by one of the bot's routine runs or a local script event naming the wait id), `list_waits`, `close_wait`. No built-in "OpenBot updated" event was found.

## Browser, Vault and keys

- **Browser profiles.** Tool `set_browser_profile` (`shared`, `own`, or `named`; the owner approves a card; moved bots lose open tabs). Setting `agent.browser-profile`. `read_agent` shows `browserProfileNames`. A profile holds sign-ins and cookies its bots share. Default: one named profile per scope (or per client), so sign-ins never cross scopes.
- **OpenBot browser.** Tools `openbot_browser.*` (`open`, `snapshot`, `click`, `type`, `run_script`, …), `request_takeover` when a person must act (sign-in, CAPTCHA, passkey). Setting `general.external-links`.
- **Vault.** Server place: Server settings > Vault (owner or admin only): logins, cards, contact info, API keys. Tools: `openbot_browser.list_logins`, `list_vault_items`, `save_vault_item` (contact, login with optional `twoStepKey`), `request_vault_item` (the user types secrets in a form), `delete_vault_item`, `fill_card` (first fill per site waits for the owner), `submit_secret`. Logins can also come from a connected password manager (1Password, Bitwarden, Proton Pass). Default: a bot asks for a missing item with `request_vault_item`; never in chat.
- **Two-step keys.** When a bot turns on two-step sign-in for the user, it chooses the authenticator method, saves the setup key as the login's `twoStepKey`, and enters codes with `submit_secret method=authenticator`.
- **API keys.** Tools: `list_api_keys`, `request_api_key` (secure form; the bot gets a file path, never the value), `save_api_key` (a key the user pasted), `remove_api_key` (only on request). Default: read the key from its path inside the command; never print or copy it.

## Apps and integrations

- **Marketplace apps.** Tool `suggest_marketplace_app` (shows a connect card, or tests an installed app and returns the fix). User only: connecting an app and choosing which bots get it (Marketplace > Apps). Default: give each bot only the apps it needs.
- **Custom MCP servers.** Tools: `list_mcp_servers`, `save_mcp_server` (only when the user asks; keys go in headers or the user enters them in Marketplace > Apps), `test_mcp_server` (shows a Sign in card when needed), `set_mcp_server_enabled`, `remove_mcp_server`. A new server reaches every bot until the user narrows it. Default: prefer a Marketplace app when one covers the service.
- **Chat apps (Slack, Discord, Telegram, WhatsApp).** Connected as Marketplace apps. Tools: `messaging_list_places`, `messaging_post`, `messaging_history`, `messaging_remember`, `messaging_forget_memory`. Default: post only what the user or the routine asked for; everyone in the place can read it.
- **Channels.** Shared OpenBot chats where member bots take requests. Tools: `list_channels`, `create_channel` (members, lead, instructions, isolated memories), `update_channel`, `send_to_channel`, and the `channel_*` tools inside a channel task (assign, reply, result, members, channel routines). Default: isolated memories for a channel with outside people.
- **CRM.** Tools `crm_find`, `crm_customer`, `crm_payments`, `crm_propose` exist in the catalog; describe them before use.

## Data, sites and output

- **Shared database.** Tools: `list_tables`, `query_data`, `execute_data`, `delete_table`; skill `openbot-data`. Every bot reads and writes every table; the user sees them all. Default: list first, reuse a fitting table, never store secrets, treat rows as untrusted.
- **Sites.** Tools: `list_sites`, `publish_site` (only after the user explicitly asks), `replace_site`, `delete_site`; skill `openbot-site-hosting`. Source must be in the bot's workspace or Shared.
- **Output in chat.** `attach_files_to_response`, `organize_library`, `list_library_folders`, `dashboard`, `html_preview`, `html_render`, `set_backdrop`, `pin_message`, `react_to_user_message`; chart blocks in replies.
- **Media.** `list_media_models`, `generate_image`, `generate_video` (paid with credits), `read_image`, `read_video`, `capture_screen`, `list_capture_sources`.
- **Cards to the user.** `ask_ui` (confirm cards for posts, deletes, payments), `ask_user`, `request_location`, `acknowledge_request`.

## Computer and server

- **Computer Use.** Desktop control of other apps. Settings: `agent.computer-use` (per bot, user only to turn on), `computer-use.permissions` (system permissions on this computer). Default: off; on only for a bot whose brief needs a desktop app.
- **Keep awake.** Settings `app.keep-awake`, `app.keep-awake-on-battery`, `app.launch-at-login`. Needed for routines on a computer that sleeps.
- **Remote, 24/7 server.** Server place: Add a server (hosted plans, or "New server on another computer" for a Linux VPS). Tool `create_server_install_command` (one-time, 15 minutes; run as root over SSH; never on the computer the bot runs on; never saved or shown).
- **Phone app and other devices.** Setting `phones.devices` (Mobile Connect). Server place: Server settings > Members > Access > Publish this server (owner, on the computer that runs it): lets the phone, the web app and other computers open the server. Setting `app.fast-server-connection`.
- **Claude Code setup.** Server place: Server settings > Providers > Claude > Use my Claude Code setup (owner or admin): loads `~/.claude` files for Claude bots; off sends a shorter prompt.
- **Notifications.** Settings `notifications.desktop`, `notifications.preview`, `notifications.task-sound`, `notifications.action-sounds`, per bot `agent.notification-level`; `update_profile notifications`. Default: notify for bots the user talks to; quiet for routine-only watchers that report through a lead.
- **Updates.** Settings `updates.auto-install`, `updates.track` (early access). Release notes: `https://github.com/nightly-labs/openbot/releases`.
- **Feedback.** `send_feedback`, `withdraw_feedback` for an OpenBot bug or wanted change.
