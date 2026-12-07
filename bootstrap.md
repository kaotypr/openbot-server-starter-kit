# Start a new OpenBot server with Server Starter Kit

Server Starter Kit is a published bot: the installer. It carries everything it needs (its instructions and the `server-setup` skill), builds the server's Bot Conventions team (Bot Conventions Lead, Bot Reviewer, Bot Builder) and hands over to Bot Conventions Lead. Nothing here needs a secret.

## The published path (usual)

1. **Install OpenBot and connect accounts.** Sign in **only** the provider accounts you want bots to use (Server settings > Providers). OpenBot can fall back to any connected provider when an account hits a usage limit, even for a bot with no backups, so an extra connection is an unplanned fallback. Disconnect built-in or free models you don't want used.
2. **Add the published Server Starter Kit bot** to the new server.
3. **Set its runtime** in its agent settings: the account and top-tier model you want for the Bot Conventions team, effort medium, no backups (or same account, ask first), no MCP apps. Setup gives the three new bots the accounts and models you choose in its question card.
4. **Turn on Agent starts new chats** (agent settings > Advanced). Without it the bot cannot reset its chat.
5. **Check its skill.** In its chat, ask "Which skills do you have?" It should list `server-setup` only (the lead's skills are inside it). If the skill came without its `references/` files, that is fine: step 0 of the skill downloads them from the public kit repo (release `v1`, no sign-in) and saves them as a new revision of the skill. Use the fallback below only if the skill itself is missing, or if the bot reports it cannot download (no network).
6. **Say "Set up this server."** Answer its one question card (your name, timezone, scopes, accounts and models, backups, optional commit identity, drift-check time).
7. **Do the user-only settings** it lists (as setting cards), then say "done".

Setup is finished when Bot Reviewer replies PASS and Server Starter Kit says: "From now on, talk to Bot Conventions Lead. You can delete me, or keep me to re-run setup checks." If anything stops it before that, say "Set up this server" again: the skill checks what exists and continues.

After setup:
- Ask **Bot Conventions Lead** for new or changed bots, rules, feature questions and guided setup ("Help me set up …": browser profiles, Vault, keys, apps, phone, 24/7 server).
- After every OpenBot update, tell Bot Conventions Lead **"OpenBot updated"**; a weekly check also runs.
- If you keep Server Starter Kit, it answers only **"re-check setup"** (read-only report) and **"repair setup"** (restores what setup created, with your yes).

## Fallback: create it by hand

Use this only if publishing did not carry the bot or its `server-setup` skill, or the server cannot reach github.com.

1. Copy this kit folder to `Shared/server-starter-kit/` on the new server: from another server, or from release `v1` of https://github.com/kaotypr/openbot-server-starter-kit ("Source code" archive, or `git clone --depth 1 --branch v1`).
2. Create a bot named **Server Starter Kit** (exact name) with the title and description in `skills/server-setup/references/team-instructions.md` (section "Server Starter Kit (the installer)"), then do steps 3–4 above.
3. In its chat, say: **"Register the server-setup skill from Shared/server-starter-kit/skills/."** It copies the folder into its own workspace and calls `openbot.create_skill` on the copy; OpenBot registers local skills only from the calling bot's workspace and only when the user asks. If a skill of that name already exists (`openbot.list_local_skills`), it installs that one instead of making a duplicate. The lead's skills are registered later, during setup.
4. Continue with steps 6–7 above.

## Add later: a fourth bot

The three-bot team covers design, independent review and building. Add a fourth only on evidence, for example:
- the lead's chats fill with research, and sub-agents can't hold it (a standing research bot that writes briefs, while the lead keeps the user contact; the reviewer must then stay separate from it, because a reviewer of its own brief is only self-correcting);
- several bots must be built in parallel, repeatedly (a second builder for one bot type).

A role that only splits one sequential job adds handoffs without speed (`Shared/research/team-design.md`). Ask Bot Conventions Lead to design it through the normal process, like any other bot.
