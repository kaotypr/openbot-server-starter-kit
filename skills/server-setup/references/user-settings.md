# Settings only the user can set

Send this list filled in, one line each, and wait for the user's "done". Show a setting card with `openbot.show_setting <id>` where an id is given (confirm the id with a word search first; ids can change between OpenBot versions); describe server places in words, with who can do it. Bot Conventions Lead's `user-setup-guide` skill covers each area in depth after the handover.

1. **Connected providers** (Server settings > Providers, owner or admin). Only the accounts you chose are connected. Disconnect any other provider or account, including built-in free models: OpenBot may fall back to a connected provider on a usage limit even when a bot has no backups.
2. **Agent starts new chats** (`agent.starts-new-chats`) on for Bot Conventions Lead, Bot Reviewer, Bot Builder and Server Starter Kit. Without it a bot cannot reset its chat, and there is no server-wide default.
3. **MCP apps** (Marketplace > Apps): none ticked for the four bots. They need only OpenBot's own tools.
4. **Keep awake** (`app.keep-awake`) and **launch at login** (`app.launch-at-login`) on the computer that runs the server, so the weekly routines run.
5. **Updates** (`updates.auto-install`): your choice. After an update, tell Bot Conventions Lead "OpenBot updated", or wait for the weekly feature check.
6. **Avatars:** the lead colour you chose for Bot Conventions Lead, if you want one; bots keep any avatar you set.
7. **Folders:** nested team folders, when a scope needs one later. Bots can make top-level folders only.
8. **Access and Computer Use** (`agent.access`, `agent.computer-use`): leave as they are; widen them for a bot only when its brief needs it.
9. **Rules for every agent** (OpenBot 0.88 or later; Server settings > Personality > Agents card > Custom behavior, owner or admin). Turn the switch on and paste this into "Rules for every agent", in one piece:
   `Before you create, change, rename, move or delete an agent, a folder or a skill, read openbot-conventions/AGENTS.md in the OpenBot Shared folder. Send such requests to Bot Conventions Lead; only its team does that work.`
   Why: every agent on the server, also one made by hand later, then knows the rules exist and who owns them. An agent's own instructions win where they differ. "About me" is optional: facts about you that every agent may use (no secrets). Older OpenBot without this switch: skip this item and say so in the report.
