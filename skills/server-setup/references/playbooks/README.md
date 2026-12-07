# Playbooks

Design checklists the Bot Conventions team uses when the user asks for a bot. A playbook is input to a brief, not a built bot: the brief still goes through sketch, Reviewer PASS and the user's yes (AGENTS.md, "Creating or changing a bot").

**Every bot** follows `build-any-bot.md` (design → capabilities → review → yes → build → verify → register), plus the type playbook below. If no type fits, `build-any-bot.md` alone is enough; say so in the brief.

| Type | File | Use when |
|---|---|---|
| Any bot | `build-any-bot.md` | Always: the end-to-end path and the capability list (tools, apps, browser profile, Vault, keys) |
| Operator | `operator.md` | A bot works in one coding workspace or set of repos |
| Tester | `tester.md` | A bot tests an app like a user and reports failures |
| Assistant | `assistant.md` | A bot watches or drafts in an app the user uses (chat, mail, tasks, calendar) |
| Researcher or analyst | `researcher.md` | A bot answers questions from sources or the user's data, with citations or numbers |
| Channel or messaging | `messaging.md` | A bot works in an OpenBot channel or a chat app (Slack, Discord, Telegram, WhatsApp) |
| Site or publisher | `publisher.md` | A bot builds and publishes sites or prepares content for publishing |
| Specialist team | `specialist-team.md` | Several bots share one domain under a lead |
| Service owner | `service-owner.md` | One bot owns a resource that others must not use directly |

Every brief answers the common questions first:
- [ ] Purpose in one sentence, and who sends it work.
- [ ] Overlap: does a bot already do this? Extend it instead when it can.
- [ ] Scope, folder, account, model tier, backups (AGENTS.md).
- [ ] Capabilities from `build-any-bot.md` §2, each marked "bot does" or "user does: <setting>".
- [ ] Skills (procedures) vs files (facts) it needs; who owns each.
- [ ] Routines: schedule, timezone, what a quiet run does (nothing).
- [ ] Approvals: which outward actions it may never take alone; any standing yes, with exact scope.
- [ ] Acceptance checks and which eval cases apply.
- [ ] Team integration list.
- [ ] User-only settings for the report.
