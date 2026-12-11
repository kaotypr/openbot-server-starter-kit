# Guided setup for the user

One section per area. Offer the list once ("Which of these do you want to set up now?" as a question card with multi-select), then do the picked areas in this order. Each step: **Ask** (only what the user knows), **Bot does** (what a bot may do itself), **User does** (a settings card via `openbot.show_setting <id>`, a server place in words, or a confirm card via `openbot.ask_ui`). Never ask for a password, key, code or card number in chat. Confirm setting ids live before showing them (`FEATURES.md`).

## 1. Providers and accounts

- Ask: which connected accounts each scope uses; what to do with extra ones.
- Bot does: `openbot.list_models`; compare with the conventions; list extra providers.
- User does: Server settings > Providers (connect, disconnect, Custom provider). Per bot: `agent.model`, `agent.backup-models` cards if the user wants to change one by hand.

## 2. Folders (sections)

- Ask: the scopes, and whether a scope needs team folders now.
- Bot does: `list_sections`, then `create_section` for missing top-level folders and `assign_agent_section` for each bot (rules in AGENTS.md "Scopes and folders").
- User does: nested team folders (bots cannot nest); drag the folder in the sidebar. Give the exact names.

## 3. Browser profiles per scope

- Ask: which scopes or clients must never share a sign-in.
- Bot does: `read_agent` (`browserProfileNames`), then propose one named profile per scope (`<Scope>`), plus `own` for a bot that must be alone.
- User does: approve the `openbot.set_browser_profile` card (the bot calls it; the owner approves). Say that moved bots lose open tabs. Then sign in once per profile when a bot asks with a takeover.

## 4. Vault: logins, cards, contacts, two-step keys

- Ask: which sites each bot needs, and which contact or card it may use. Never the values.
- Bot does: `openbot_browser.list_logins` / `list_vault_items` to see what exists; `request_vault_item` for each missing login, card or contact (the user types secrets in the form); `save_vault_item kind=contact` for contact details the user gives.
- User does: fill the Vault form; or open Server settings > Vault (owner or admin) to import, edit or remove. A connected password manager (1Password, Bitwarden, Proton Pass) also works.
- Two-step: when a bot turns on two-step sign-in for the user, it picks the authenticator method, saves the setup key as the login's `twoStepKey`, and enters the code with `submit_secret method=authenticator`. Tell the user the key is now in the Vault.

## 5. API keys

- Ask: which service and which bots need it.
- Bot does: `list_api_keys`; if missing, `request_api_key` with the variable name the program reads (the user enters it in a secure form; the bot gets a path). A key the user already pasted: `save_api_key` at once, don't repeat it.
- User does: enter the key in the form; manage or copy keys in Server settings > Vault > API keys.

## 6. Marketplace apps and MCP servers per bot

- Ask: which service each bot needs, read-only or write.
- Bot does: `suggest_marketplace_app <app>` (connect card, or a test and fix for an installed app); for a custom server, `list_mcp_servers`, then `save_mcp_server` only on the user's request; `test_mcp_server` after.
- User does: connect and sign in; in Marketplace > Apps, tick only the bots that need each app (a new server reaches every bot until narrowed). Key for an MCP server: entered in Marketplace > Apps, not chat.

## 7. Chat apps and channels

- Ask: which Slack, Discord, Telegram or WhatsApp places bots may read or post in; who outside may talk to a bot.
- Bot does: `messaging_list_places` after the app is connected; `list_channels`, then `create_channel` (members, lead, instructions, isolated memories) when the user wants a shared chat.
- User does: connect the chat app (`suggest_marketplace_app`); approve posts on confirm cards.

## 8. Routines and webhooks

- Ask: what should run when, in which timezone; what external event should start work.
- Bot does: `create_routine` / `update_routine` for the bot; `create_webhook_routine` only in a turn the user's message started. Give the URL and request format.
- User does: copy the signing secret from Routines settings into the sending system (never into chat); `agent.routines` card to review.

## 9. New chats and notifications

- Ask: which bots should notify them, and how.
- Bot does: `update_profile notifications` per bot.
- User does: `agent.starts-new-chats` on for every bot (card per bot); `notifications.desktop`, `notifications.preview`, `agent.notification-level`.

## 9a. Rules for every agent (OpenBot 0.88+)

- Ask: is the conventions pointer still in Server settings > Personality > Custom behavior > "Rules for every agent"; anything for "About me".
- Bot does: give the exact pointer text from the installer's `user-settings.md` item 9; keep server rules in `Shared/openbot-conventions/AGENTS.md`, not in that box, so the box stays one pointer.
- User does: turn the switch on and paste the text (owner or admin only). A change reaches every agent on its next turn.

## 10. Access, folders and Computer Use

- Ask: which bot needs files outside its workspace, or a desktop app.
- Bot does: `add_agent_folders` (owner approves a card); narrow access with `update_profile access=workspace`.
- User does: `agent.access` or `agent.computer-use` to widen; `computer-use.permissions` if Computer Use is not ready.

## 11. Shared database, sites and memory

- Ask: which records several bots should share; whether any bot may publish a site.
- Bot does: `list_tables` before creating one; note in the brief which bot owns each table. Sites only on the user's explicit request (`publish_site`).
- User does: review memories in `agent.memories`; turn `agent.builtin-memory` off only when using another memory app.

## 12. Phone, remote and 24/7 server

- Ask: should bots keep working when this computer is off; do they use the phone app.
- Bot does: for a VPS the user owns, ask for the SSH address and run `create_server_install_command` there over SSH (never on this computer, never saved or shown).
- User does: `phones.devices` (Mobile Connect) to pair a phone; Server settings > Members > Access > Publish this server (owner, on the computer that runs it) so the phone and web app reach it; `app.keep-awake` and `app.launch-at-login` on a computer that runs routines; Add a server for a hosted plan. Remind: bots and the kit must be set up again on a new server.

## 13. Updates

- Ask: install updates automatically? early access?
- User does: `updates.auto-install`, `updates.track`. Then say "OpenBot updated" after each update, or rely on the weekly feature check.

End: one summary of what is done, what the user still has to do (with the setting names), and where decisions were recorded.
