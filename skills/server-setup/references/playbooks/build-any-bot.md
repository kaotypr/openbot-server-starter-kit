# Playbook: building any bot, end to end

The path every bot takes, whatever its type. The type playbook adds its own checks on top. Facts about OpenBot features: `Shared/openbot-conventions/FEATURES.md` (live list: `features-inventory.md`).

## 1. Design (Bot Conventions Lead)

- [ ] Five-line sketch to the user: purpose, name, folder, model, will and won't do. Get the direction first.
- [ ] Overlap: `openbot.list_agents` and `REGISTRY.md`. Extend an existing bot when it can do the job.
- [ ] Pick the type playbook; if none fits, use only this one and say so in the brief.

## 2. Capabilities (in the brief, each marked "bot does" or "user does: <setting>")

- [ ] **Tools:** which OpenBot tools it calls (from FEATURES.md). Anything risky (posts, deletes, payments, publishes) gets an approval line.
- [ ] **Apps:** Marketplace app per service (`suggest_marketplace_app`); a custom MCP server only when no app covers it. Read-only where the job allows. The user ticks only this bot in Marketplace > Apps.
- [ ] **Browser profile:** the scope's named profile, or `own` for a bot whose sign-ins must be alone. Never a profile shared with another scope.
- [ ] **Vault:** each login, card or contact it needs, by site and label, and who adds it (`request_vault_item`). Two-step keys only for logins the bot signs in to itself.
- [ ] **API keys:** variable names it reads, requested with `request_api_key`; shared with all bots or only this one.
- [ ] **Routines or webhooks:** schedule and timezone, or the event source; what a quiet run does (nothing).
- [ ] **Channels or chat apps:** places it reads or posts in; who may talk to it.
- [ ] **Data:** shared tables it owns or reads; sites it may publish (only on explicit request).
- [ ] **Computer:** folders beyond its workspace, Computer Use, Local scripts: off unless needed, with the reason.
- [ ] **Notifications:** on for bots the user talks to; off for watchers that report through a lead.
- [ ] Scope, folder, account, model tier, backups, skills, files (AGENTS.md).
- [ ] Approvals, acceptance checks, eval cases, team integration list.

## 3. Review (Bot Reviewer)

- [ ] PASS or numbered fixes, checked against AGENTS.md, this playbook, the type playbook and FEATURES.md (every tool and setting named must exist).
- [ ] Each change to the brief is reviewed again.

## 4. User's yes

- [ ] The final proposal shows the brief's capability list with "user does" items, and the integration edits. Nothing is built without the user's yes.

## 5. Build (Bot Builder)

- [ ] `create_agent`, then `update_profile`: account, model, effort, backups, notifications; `assign_agent_section`.
- [ ] Skills (`install_local_skill`), routines (`create_routine`), folders (`add_agent_folders`), browser profile (`set_browser_profile`, owner approves).
- [ ] Integration edits on other bots' descriptions (each under 2,000 characters).
- [ ] Requests the user must answer: Vault items, API keys, app connections, sign-in takeovers. Never secrets in chat.

## 6. Verify

- [ ] Builder: `read_agent` and compare every field with the brief; one harmless smoke task per capability (an app read, a browser page that needs the profile's sign-in, a routine test run with `test_routine`).
- [ ] Reviewer: checks the live bot, not the read-back text; runs the type's eval cases.

## 7. Register and report (Bot Conventions Lead)

- [ ] REGISTRY.md row: id, folder, lead, model, account, backups, apps, browser profile, skills, routines, new chats on.
- [ ] Report: who did what, the Reviewer verdict, and the user-only settings as cards (`agent.starts-new-chats`, Marketplace > Apps for this bot, any Access or Computer Use).
