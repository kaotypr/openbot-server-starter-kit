# Setup check for Bot Reviewer

Server Starter Kit sends this to Bot Reviewer after the handover, with the read-backs and paths. Bot Reviewer replies PASS, or FIX with numbered fixes. Each item is checked with read-only tools, not taken from the message. The installer also runs this list itself for "re-check setup".

- [ ] Bot Conventions Lead, Bot Reviewer and Bot Builder exist once each, in the `Bot Conventions` folder; no second Bot Conventions team. Server Starter Kit exists once.
- [ ] Each of the three reads back the account, model, effort and backups the user chose.
- [ ] Skills (`openbot.read_agent`): Bot Conventions Lead has conventions-lead, openbot-features and user-setup-guide; Server Starter Kit has only server-setup; Bot Reviewer and Bot Builder have none of these. Memories can only be listed by their owner: Server Starter Kit includes its `openbot.list_memories` result, which should hold no server facts.
- [ ] Each description starts with `You are <exact name>`, has the reset line, and is under 2,000 characters. Bot Reviewer and Bot Builder name Bot Conventions Lead with its id; the lead names both with their ids; Server Starter Kit's description holds no ids or server facts and says it only re-checks or repairs setup.
- [ ] The connected providers match the user's choice, or the user has recorded a decision about each extra one.
- [ ] The user has confirmed Agent starts new chats (`agent.starts-new-chats`) on for all four bots, and MCP apps none.
- [ ] The user has confirmed "Rules for every agent" is on with the conventions pointer (`user-settings.md` item 9), or the report says this OpenBot has no such switch.
- [ ] `Shared/openbot-conventions/AGENTS.md` and `CHANGELOG.md` have no lowercase `<placeholder>` left; `FEATURES.md` exists; AGENTS.md names Bot Conventions Lead as owner and Server Starter Kit as the installer with no team role.
- [ ] `features-inventory.md` exists, dated in this setup, written by Bot Conventions Lead, with a version (or "unknown"), a tool list and a settings list.
- [ ] `REGISTRY.md` lists the four bots with ids matching `openbot.list_agents`, Server Starter Kit as "installer, retired".
- [ ] Exactly one "Weekly drift check" routine on Bot Reviewer and one "OpenBot feature check" routine on Bot Conventions Lead, both in the user's timezone; no routine on Server Starter Kit.
- [ ] `Shared/research/playbooks/` (with `build-any-bot.md`), `Shared/research/evals/` and `Shared/research/team-design.md` exist.
- [ ] Bot Conventions Lead replied "ready" to the handover message.
