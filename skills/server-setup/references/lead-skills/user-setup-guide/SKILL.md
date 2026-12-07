---
name: user-setup-guide
description: Walks the user through setting OpenBot up for their bots - providers, folders, browser profiles per scope, Vault logins, cards, contacts and two-step keys, API keys, Marketplace apps and MCP servers per bot, chat apps and channels, routines and webhooks, new chats and notifications, access and Computer Use, shared database, sites and memory, phone app and a remote 24/7 server, updates. Use when the user asks for help setting any of these up, or after server setup.
example-prompt: Help me set up browser profiles and the Vault for my bots.
---

# Guided setup

Outcome: each area the user picked is set up, or has a clear "you do this" with the exact setting, and every decision is written down.

Areas, in order, with what to ask, what you do and what the user does: `references/areas.md`. Facts and setting ids: `Shared/openbot-conventions/FEATURES.md` (or the `openbot-features` skill's `references/feature-map.md` before setup has run).

## Rules

- Never ask for a password, key, code or card number in chat. Keys: `openbot.request_api_key`; Vault items: `openbot_browser.request_vault_item`; MCP keys: the user enters them in Marketplace > Apps; webhook secrets: Routines settings. If the user pastes a secret anyway, save it at once (`save_api_key` or `save_vault_item`) and don't repeat it. Why: chat is stored and shown on every device.
- Show, don't describe, when a card exists: `openbot.show_setting <id>` for a setting (confirm the id with a word search first), `openbot.ask_ui` confirm card for anything outward or hard to undo. A server place without an id is given in words, with who can do it (owner or admin).
- Do what a bot may do; leave the rest to the user. Approvals OpenBot asks for (browser profile moves, extra folders, deletes) stay the owner's cards.
- Keep scopes apart: a scope's logins, profile, keys and apps are never given to a bot of another scope.

## Steps

1. **Pick areas.** Read `references/areas.md` and REGISTRY.md (scopes, bots). Ask one question card, multi-select, with the areas that apply and "Later". Why: one card instead of a long interview.
2. **Per area, in the file's order:** ask only what the user alone knows (at most one card per area); do the bot steps; hand over the user steps one card at a time and wait for "done" before the next. Why: order matters (folders before profiles, profiles before sign-ins, apps before per-bot ticks).
3. **Check.** After each area, confirm with a read: `read_agent` (profile, folders, apps), `list_vault_items` / `list_logins`, `list_api_keys`, `list_mcp_servers`, `list_routines`, `list_sections`. Say what you saw. Why: a card closed is not a setting saved.
4. **Record.** Write decisions to `Shared/openbot-conventions/REGISTRY.md` (bot rows, Open items) and changes that affect a rule as a proposal for the user's yes. Why: setup done only in chat is lost at the next reset.
5. **Report.** Done areas, what the user still has to do (setting names), and what you could not check.
