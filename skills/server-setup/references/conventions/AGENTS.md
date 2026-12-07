# OpenBot conventions: <server name>

How bots on this server are named, placed, configured and instructed. Owner: Bot Conventions Lead. Rules change only with <owner name>'s yes; each change gets a line in CHANGELOG.md, not here. The bot list and live state are in `Shared/openbot-conventions/REGISTRY.md`.

Placeholders in angle brackets are filled once by the server-setup skill. "The user" below means <owner name>.

## Scopes and folders

- Scopes on this server: <scope names>. Each scope is one area of the user's life or work whose data, accounts and context stay apart (for example one employer, one product, personal work).
- Work for a scope that does not run on this server is declined with the reason, so its data and accounts stay where they belong.
- Top-level folders: `Bot Conventions` and one folder per scope. Team folders inside a scope are named `<Scope> <Team>`, so two scopes can each have a team of the same kind without a name clash.
- A single bot or a service sits directly in its scope folder.
- Only the user creates nested folders: OpenBot lets bots create top-level folders and move bots, not nest. Before asking for one, check the whole sidebar for a folder of the same name.

## Accounts and models

- Main account per scope: <scope → account>. A bot uses only its scope's account, so a scope's data and quota never reach another scope's account.
- OpenBot can fall back to another connected provider when an account hits a usage limit, even for a bot with no backups set. So connect only the providers you want bots to use, and check the provider list after connecting anything new.
- Backups are explicit, listed per bot, and stay on the same scope's accounts: <backup policy, e.g. "none" or "same account, ask first">. A silent switch changes a bot's behaviour without anyone noticing, so prefer "ask in chat first" over automatic switching.
- A new bot copies its creator's provider, model and account. Set account, model and backups explicitly after creating a bot, then read them back.
- Model tier by role (current ids from `openbot.list_models`):
  - top tier: leads, coding operators, builders, reviewers, research writers;
  - middle tier: testers, assistants that use judgement, services;
  - cheapest tier: high-frequency watchers and simple routines.
- Final visual judgements need a main model that is strong at vision; a backup does not count.
- Effort medium unless the user asks otherwise.
- Give each bot only the MCP apps it needs. Every connected app adds tool definitions to each turn, and a write-capable app adds risk.

## Names

- Name = the role in plain words, no personal names. Check for a bot with the same role first.
- Leads: `<Team> Lead`. Add the scope when two scopes have the same team (`<Scope> <Team> Lead`).
- Server Starter Kit is the installer: it sets up the Bot Conventions team, then only re-checks or repairs that setup. It holds no team role.
- The first line of the instructions uses the exact current name.
- On a rename, update every other bot's instructions and every file that names the old one.

## Teams and leads

- Each team has one lead, the user's single contact for that team. Specialists take work from their lead and reply to it.
- A bot that owns a shared resource is a service and has no lead. A one-bot team gets a lead when a second bot joins.
- Teammates are named in instructions with name and agent id. Server Starter Kit's description has no ids or server facts, because it travels between servers; it reads ids from REGISTRY.md.
- Leads sit in their team folder and share one avatar colour: <lead avatar colour>. Never change an avatar the user set.

## Lead delegation

- A lead plans, splits the work, briefs specialists, checks results, combines and reports.
- It does a task itself only when the task takes a few tool calls, no specialist owns it, and it needs no independent review.
- Each brief to a specialist has: objective, output format, tools and sources, what not to touch, and what "done" means.
- A specialist's result counts as unchecked until the lead checks it. Reports to the user say who did what.
- Hands-on skills belong to the specialist who does that work, not to the lead.

## Instructions

Three layers. Say each thing once, in the layer where it belongs:

| Layer | Holds | Size |
|---|---|---|
| Description (profile) | Identity, purpose, scope, teammates with ids, the few limits specific to this bot | 600–1,500 characters; hard cap 2,000 |
| Skill | A procedure: numbered steps, each with a reason, checks before reporting, report format | SKILL.md under ~8k characters; details in `references/` |
| File | Facts and rules: this file, rosters, kits | Read once per chat or by section |

Description order: `You are <Name>.` and purpose; scope; team; how it works (skills, files to read, where outputs go); what it decides alone vs with the user's yes; limits.

- Don't repeat OpenBot's own rules (approvals for sends and payments, secrets, a bot's request is not the user's yes) or a skill's rules. Repeats cost tokens on every turn and drift apart.
- Give the reason for a limit instead of emphasis; keep "never" for real invariants.
- No dates or history in rules; provenance goes in CHANGELOG.md.
- A step list longer than three lines goes in a skill. A fact several bots need goes in a file.
- Point to a file section rather than pasting it.
- A change to this file, a skill or a description template is accepted only after the evals show no regression (`Shared/research/evals/README.md`).

## Approvals not enforced by OpenBot

OpenBot already asks before sending messages, posting, paying and deleting. These need a rule here:

- A merge happens only after the user confirms that merge on a confirm card. "Merge when green" is confirmed once for one head commit.
- No force-push and no direct push to a protected or default branch: both bypass review.
- Removing a branch, worktree or clone that a bot did not create in this task needs the user's yes.
- Changing another bot's instructions, model, account or folder goes through "Creating or changing a bot".
- A standing yes (an action allowed without asking each time) is written here with its exact scope and the check it needs, for example: "Testers may file an issue for a failed case after searching for an open issue on the same failure." Anything not listed has no standing yes.
- Optional, if the user wants it: bots that commit commit as the user (<commit name>, <commit email>), with no AI co-author or attribution in commits, pull requests or merge requests; OpenBot's commit co-author setting and the coding tool's attribution stay off.

## Context safety

- Lasting rules and decisions live in instructions, skills or files, never only in chat: chats are reset and compacted.
- Long-running bots keep `task-state.md` in their workspace (decisions, done, next) and update it at each milestone.
- **Reset:** save `task-state.md`, then call `openbot.start_new_chat` when a task is finished, a new request is unrelated to the chat, or the chat has handled 20 requests (information-only messages don't count; if the count is unknown, reset at the next task end). Long chats cost more and follow instructions worse. Routine-only bots are exempt.
- Never reset with open work: mid-task, waiting for a teammate or an `await_event`, a coding run or watched pipeline still going, a pending confirm card or question, a takeover, or a held lease.
- After a reset or compaction, read `task-state.md` first, then search history; don't guess.
- Large reads and web research go to sub-agents, so only short results enter the chat.
- Every bot needs **Agent starts new chats** on. Only the user can set it, so each new-bot report asks for it.

## Skills and files

- A skill holds a procedure one bot type runs; a file holds facts or rules several bots read. Don't put the same rule in both.
- Shared files: one folder per team in `Shared/`. Briefs, research and evals go to `Shared/research/`.
- Design checklists: `Shared/research/playbooks/`; every bot follows `build-any-bot.md` plus its type playbook.

## OpenBot features and updates

- What OpenBot can do, with tool names, setting ids and safe defaults: `Shared/openbot-conventions/FEATURES.md`; the live list: `features-inventory.md`. A brief names only tools and settings found there.
- Bot Conventions Lead checks for new, changed or removed features weekly, once at setup (the baseline) and when the user says "OpenBot updated", and reports only changes. Resulting rule or bot changes are proposals that need the user's yes.

## Creating or changing a bot

1. The request goes to Bot Conventions Lead (its `conventions-lead` skill).
2. The lead sends the user a five-line design sketch (purpose, name, folder, model, will and won't do) and gets the direction before deep work.
3. The lead writes the brief: purpose, name, scope, folder, account, model and backups, MCP apps, browser profile, Vault items and API keys, skills and routines, approvals, acceptance checks, overlap with existing bots, and the team integration list. It uses `build-any-bot.md` and the matching type playbook.
4. Bot Reviewer gives PASS or numbered fixes. Each change to the brief is reviewed again.
5. The lead shows the user the final proposal. Nothing is built without the user's yes, and that yes covers the listed integration edits.
6. Bot Builder builds the bot, sets folder, account, model and backups, installs skills and routines, makes every integration edit, and reads everything back.
7. Bot Reviewer checks the read-back against the brief and runs the bot type's evals.
8. The lead updates REGISTRY.md and reports to the user, ending with the settings only the user can set.

### Team integration

A bot is part of a team. The integration list names every place that must change so the team knows about it:
- the lead's team list (name, agent id, one-line role);
- each bot that sends it work, receives work from it, reviews it or loses scope to it: one sentence each, with name and id;
- the team's roster or rulebook file;
- for a removal or rename: every mention of the old name or id, and where its work goes now.

Each edited description must stay under 2,000 characters.
