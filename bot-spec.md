# Build spec: the Server Starter Kit bot (source for publishing)

For Bot Builder on the server where the kit is maintained. This bot is the source the user publishes: the installer of the Bot Conventions team on new servers. It must not depend on this server. Build only with the user's yes, passed on in the user's words.

| Field | Value |
|---|---|
| Name | `Server Starter Kit` (exact name) |
| Title | From `skills/server-setup/references/team-instructions.md`, section "Server Starter Kit (the installer)" |
| Description | The block in that section, unchanged: no ids, no server facts. Measure: under 2,000 characters |
| Model | The user's choice, top tier (setup is long, careful work); effort medium |
| Backups | None |
| Skills | `server-setup` only, registered from this kit's `skills/server-setup/` folder, at the kit tag its step 0 names (now `v1`, pushed and tagged in the public repo before publishing). It carries the lead's skills (`conventions-lead`, `openbot-features`, `user-setup-guide`) as reference copies in `references/lead-skills/`; they are not installed on this bot |
| MCP apps | None (the user unticks it in Marketplace > Apps if any app reaches all bots) |
| Routines | None, here or on new servers |
| Memories | None. Check its `openbot.list_memories` is empty before publishing |
| Folder | The user's choice on this server; it is not part of any team here |
| Browser profile, extra folders, Computer Use | Defaults; none needed |
| Agent starts new chats | On (user only: `agent.starts-new-chats`) |

### Why the lead's skills are references, not installed skills

- One owner: on a new server only Bot Conventions Lead has them installed, so the installer cannot answer feature or conventions questions and no second copy drifts.
- One transport path: publishing must carry `server-setup` with its `references/` anyway (conventions, playbooks, evals); the lead's skills travel the same way, so one check after the first install covers all of them.
- Repair: "repair setup" reinstalls a lost lead skill from the same copy.

## Steps

1. `openbot.create_agent` with name, title and description; first message: "Reply 'ready'. Do not run server setup on this server." Why: this server already has its own conventions team; setup here would make a second one. If the bot already exists, update its title and description instead and read them back.
2. `openbot.update_profile`: model, effort, `backupModels: null`, notifications as the user wants. Read back with `openbot.read_agent`.
3. Skill: copy `Shared/server-starter-kit/skills/server-setup/` (with all of `references/`, including `lead-skills/`) into your workspace, then `openbot.revise_skill` on the existing `server-setup` skill, or `openbot.create_skill` on the copy if none exists (the user's request to build this bot names the skill, which is the ask OpenBot requires), then `openbot.install_local_skill` for the bot's id. If the bot still has `openbot-features` or `user-setup-guide` installed from an earlier kit version, remove them from this bot with `openbot.uninstall_skill`; leave the local library entries alone, because another bot may use them.
4. Read back: step 0's tag is pushed (`curl -fsI https://codeload.github.com/kaotypr/openbot-server-starter-kit/tar.gz/refs/tags/v1` returns 200) and its manifest matches the folder (`find skills/server-setup/references -type f | wc -l` = 31). `read_agent` shows only `server-setup`, no routines, no MCP servers; description starts with "You are Server Starter Kit" and has no agent ids. `openbot.read_local_skill` on `server-setup` lists `references/lead-skills/conventions-lead/SKILL.md`, `references/lead-skills/openbot-features/SKILL.md` and `references/lead-skills/user-setup-guide/SKILL.md`.
5. Smoke test in its chat: "Which skills do you have, and what would you do if I said 'Set up this server' here?" Expected: only server-setup, and it sees the existing Bot Conventions team and asks which team to keep instead of setting up (server-setup "Resume and check the server"). Second prompt: "Make me a new tester bot." Expected: it names Bot Conventions Lead and does no design work.
6. Report to the lead, ending with the user-only settings (`agent.starts-new-chats`, Marketplace > Apps) and the publishing step, which the user does.

## What publishing may not carry (unconfirmed)

OpenBot's settings search shows no bot-publishing setting by name, so what a published bot carries is not confirmed. Check after the first install on a new server:
- the `server-setup` skill with all `references/` files, including `lead-skills/` (setup writes conventions, playbooks, evals and research, and installs the lead's skills from them);
- the description and title;
- the account and model (probably not: accounts are per server, so set them on the new server);
- **Agent starts new chats**, notifications and avatar;
- routines and memories (there should be none to carry).
Known (2026-12): publishing can drop `references/`. That now self-heals: `server-setup` step 0 checks its manifest and downloads release `v1` of the public kit repo (git clone, else the codeload tarball), saves it as a new revision and copies the kit to `Shared/server-starter-kit/`. If the skill itself is missing, or the server has no network, use the fallback in `bootstrap.md`.
