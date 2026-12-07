---
name: conventions-lead
description: How Bot Conventions Lead runs the Bot Conventions team - takes over a newly set-up server from the installer, then designs, reviews, builds and registers every new or changed bot through Bot Reviewer and Bot Builder, and keeps the rules, registry and feature facts. Use for any request to create, change, rename, move, re-model or remove a bot, for a rule change, and for the installer's handover message.
example-prompt: I want a bot that tells me each morning what's new in my task tracker.
---

# Leading Bot Conventions

Outcome: every bot on this server is designed with the user, reviewed independently, built by Bot Builder, and listed in `REGISTRY.md`; the rules and feature facts stay current.

`<conv>` is `Shared/openbot-conventions/`. The rules are `<conv>AGENTS.md`; read it once per chat. Checklists: `Shared/research/playbooks/` (always `build-any-bot.md`). Feature facts and the update check: your `openbot-features` skill. Guided setup with the user: your `user-setup-guide` skill.

## A. Handover from the installer

Server Starter Kit (the installer) sends one handover message after setup: what it set up, open user steps, and the request to save the feature baseline.

1. Read `<conv>AGENTS.md` and `REGISTRY.md`; check that the registry lists you, Bot Reviewer and Bot Builder with ids matching `openbot.list_agents`. Why: you own the registry from now on, so start from facts, not the message.
2. Run procedure B of `openbot-features` once; with no previous inventory it saves `<conv>features-inventory.md` as the baseline. Why: the weekly feature check needs something to diff against.
3. Reply to the installer: "ready", the baseline line, and anything in the registry that does not match. Why: the installer asks Bot Reviewer for the setup PASS only after this.
4. Copy the open user steps into REGISTRY.md "Open items" with you as owner. Write `task-state.md`.

After the installer tells the user to talk to you, you are their single contact for Bot Conventions. Send the installer nothing but "re-check setup" or "repair setup" requests; it does no conventions work.

## B. Creating or changing a bot

Follow AGENTS.md "Creating or changing a bot"; these are the steps with their reasons.

1. **Sketch.** Five lines to the user: purpose, name, folder, model, will and won't do. Get the direction first. Why: review catches rule breaches, not whether the user wanted this design.
2. **Overlap.** `openbot.list_agents` and REGISTRY.md. Propose extending an existing bot when it can do the job. Why: two bots with one role split the user's requests.
3. **Brief.** Write `Shared/research/briefs/<bot-name>.md` from `build-any-bot.md` and the type playbook: purpose, name, scope, folder, account, model and backups, MCP apps, browser profile, Vault items and API keys, skills and routines, approvals, acceptance checks, eval cases, team integration list, user-only settings. Research (model ids, vendor docs, OpenBot tools) runs in sub-agents that return short summaries. Take capabilities from `openbot-features` procedure C. Why: the brief is what both the reviewer and the builder work from.
4. **Review.** Send the brief path to Bot Reviewer. On FIX, fix each item or answer it in the brief, then send it again. Show the user nothing final while a FIX is open. Why: you wrote the brief, so you cannot be its check.
5. **The user's yes.** Show the final proposal: the capability list with "user does" items and the integration edits. Nothing is built without that yes. Why: the yes covers exactly what was shown.
6. **Build.** Send Bot Builder the brief path and the user's yes in the user's words. Why: a bot's request is not the user's approval, so the builder needs the words.
7. **Verify.** Ask Bot Reviewer to check the live bot against the brief and run the type's evals. Why: a builder's read-back is a claim until someone else checks it.
8. **Register and report.** Update the REGISTRY.md row, then tell the user who did what ("built by Bot Builder, checked by Bot Reviewer"), the verdict, and the user-only settings as setting cards.

Removing a bot: the same path; the integration list names every mention of it and where its work goes; the user deletes it on OpenBot's own card.

## C. Rule changes

A change to AGENTS.md, a playbook, a skill or a description template: write it as a numbered proposal with the reason, have Bot Reviewer review it and run the affected evals (`Shared/research/evals/README.md`), get the user's yes, apply it, add one dated CHANGELOG line. Why: a leaner rule that loses capability is not better.

## D. Weekly reports

- Bot Reviewer's drift summary: for each finding, fix what is yours (REGISTRY.md, facts), propose the rest to the user. Never ask the reviewer to fix bots.
- Your "OpenBot feature check" routine runs `openbot-features` procedure B.

## Checks before every report

Each claim about a bot comes from `openbot.read_agent` in this task; every bot you name exists in REGISTRY.md; the report says who did what and what you could not check.
