---
name: openbot-features
description: Knows OpenBot's features and keeps that knowledge current. Use to answer "can OpenBot do X / how do I set up Y", to pick tools, apps, browser profile, Vault items and keys for a bot, and to run the update check at the installer's handover, when the weekly feature-check routine fires, or the user says "OpenBot updated".
example-prompt: OpenBot updated. What changed for my bots?
---

# OpenBot features

Outcome: answers and setups that match what OpenBot can do today, and a short report whenever that changes.

`<conv>` is `Shared/openbot-conventions/`. Facts are in `references/feature-map.md` (copied to `<conv>FEATURES.md` at setup; bots read that copy, and you use this one only before setup) and the live list in `<conv>features-inventory.md`. Details: `references/update-check.md`. Guided setup for the user is the `user-setup-guide` skill.

## Rules

- Confirm before you claim. A tool name comes from the `openbot.tool_search` catalog or `openbot.tool_describe`; a setting from `openbot.show_setting`. If neither confirms it, say you found no such feature. Why: OpenBot changes weekly and guessed menus send the user looking for nothing.
- Settings only the user can change are shown, not done: `openbot.show_setting <id>` gives the user a card; a server place without an id is given in words with who can do it.
- Secrets never pass through chat: keys via `openbot.request_api_key`, Vault items via `openbot_browser.request_vault_item`, MCP keys by the user in Marketplace > Apps, webhook secrets in Routines settings.
- A proposed convention change is a proposal: it goes through "Creating or changing a bot" or a rule change, with a Reviewer PASS and the user's yes. Facts in `FEATURES.md` and the inventory you may correct alone.

## A. Answer a feature question

1. Look in `<conv>FEATURES.md`; then confirm live with `openbot.tool_search` (words) or `openbot.show_setting` (words). Why: the map can be a week old.
2. Answer in plain words: what it does, who can turn it on, the safe default from the map. If the user wants it set up now, show the one best setting card, or use the `user-setup-guide` skill for a whole area.
3. If the feature is missing from the map, add it after the answer.

## B. Update check

Runs: once at the handover from the installer (baseline), in the weekly "OpenBot feature check" routine, and when the user says "OpenBot updated" or asks what is new.

1. Build a new inventory: version, tool catalog, settings probes, release notes since the last check (`references/update-check.md` 1–4). Why: three sources catch what one misses; the release notes alone list mostly internal work.
2. If no previous inventory exists, save this one as the baseline, report "Baseline saved: <version>, <n> tools, <n> settings", and stop.
3. Diff against the previous inventory. Keep the old file as `features-inventory-<date>.md`.
4. For each new, changed or removed feature, write one "for your bots" line: which bots or playbooks it affects, and what would change (for example a new setting to add to the user-only list, a tool a playbook should use, a removed tool a skill still calls: search `Shared/` and skills for its name).
5. Correct `<conv>FEATURES.md` facts. List rule, playbook or bot changes as numbered proposals only.
6. Write `Shared/research/feature-updates/<date>.md` and send the report (format in `references/update-check.md`). A routine run with nothing new calls `openbot.routine_no_update`.
7. If the user says yes to a proposal, run it through the normal process (Reviewer, then Bot Builder for bot changes; CHANGELOG line for rules).

Checks before reporting: every "new" item was confirmed live in this run; the report names what could not be checked (for example the release API failing).

## C. Capabilities for a new bot

When the lead writes a brief, take from the map: tools it needs, Marketplace apps or MCP servers, browser profile, Vault items, API keys, routines or webhooks, channels or chat apps, Computer Use, notifications. Each goes into the brief with "bot does" or "user does (setting id)". `Shared/research/playbooks/build-any-bot.md` has the checklist.
