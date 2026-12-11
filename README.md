# Server Starter Kit

The source of the **Server Starter Kit** bot: a published OpenBot bot that installs the Bot Conventions team on any new server (Bot Conventions Lead, Bot Reviewer, Bot Builder), hands over to Bot Conventions Lead, and afterwards only re-checks or repairs that setup. It holds no team role. Everything it needs travels inside it: its description and one skill, `server-setup`, which carries the conventions, playbooks, evals, research and the lead's three skills as reference copies.

This folder is also the public repo [kaotypr/openbot-server-starter-kit](https://github.com/kaotypr/openbot-server-starter-kit). OpenBot can drop a skill's `references/` when a bot is published, so `server-setup` step 0 downloads its own files from a tagged release of the repo (`git clone --depth 1 --branch <tag>`, else the codeload tarball), saves them as a new revision of the skill and copies the kit to `Shared/server-starter-kit/`. The repo is public: no sign-in, no secret.

Nothing here belongs to a particular person, company or server. Server-specific values are placeholders in angle brackets (`<owner name>`, `<scope names>`, `<timezone>`), filled in by setup.

## Files

| File | Role |
|---|---|
| `bootstrap.md` | **Start here.** User guide: add the published bot, set its runtime, say "Set up this server"; fallback to create it by hand |
| `bot-spec.md` | Build spec for Bot Builder: the source bot to publish, and what publishing may not carry |
| `skills/server-setup/` | The installer's only skill: questions, write-out to `Shared/`, the three bots, the lead's skills, routines, registry, user-only settings, handover, Reviewer check; then "re-check setup" and "repair setup" (`references/recheck-repair.md`). Safe to rerun |
| `skills/server-setup/references/lead-skills/` | The lead's skills, installed on Bot Conventions Lead at setup: `conventions-lead` (handover and the bot creation process), `openbot-features` (feature map with confirmed tool names and setting ids, and the update check), `user-setup-guide` (guided setup: providers, folders, browser profiles, Vault, API keys, apps and MCP, chat apps and channels, routines and webhooks, notifications, access and Computer Use, data and sites, phone and 24/7 server, updates) |
| `skills/server-setup/references/conventions/` | Templates of `AGENTS.md` (the rules) and `CHANGELOG.md` |
| `skills/server-setup/references/team-instructions.md` | The four descriptions (installer, lead, reviewer, builder) and the two weekly routines |
| `skills/server-setup/references/playbooks/` | `build-any-bot.md` for every bot, plus type playbooks: operator, tester, assistant, researcher or analyst, channel or messaging, site or publisher, specialist team, service owner |
| `skills/server-setup/references/evals/` | How to prove a bot or rule change keeps its capability: method, case template, example cases (lead, reviewer, installer) |
| `skills/server-setup/references/research/team-design.md` | Why the team has three bots, from public sources |

## How to use it

- **Usual:** add the published Server Starter Kit bot on the new server and say "Set up this server" (`bootstrap.md`). If its skill arrived without `references/`, it fetches them itself.
- **By hand (no network, or no published bot):** download the release (`git clone --depth 1 --branch v3 https://github.com/kaotypr/openbot-server-starter-kit.git`, or the "Source code" archive of release `v3`), copy the folder to `Shared/server-starter-kit/` and follow the fallback in `bootstrap.md`.

## How it works on a new server

1. The user adds the published bot, sets its account and model, turns on new chats and says "Set up this server" (`bootstrap.md`). Step 0 checks `references/` against the manifest in SKILL.md (31 files) and downloads release `v3` if any are missing.
2. Setup writes `Shared/openbot-conventions/` (AGENTS.md, CHANGELOG.md, REGISTRY.md, FEATURES.md) and `Shared/research/` (playbooks, evals, team-design.md), creates the three bots with explicit accounts, models and folders, installs the lead's skills, creates the two weekly routines (drift check on Bot Reviewer, feature check on Bot Conventions Lead), and writes the registry with Server Starter Kit as "installer, retired".
3. Handover: the lead takes over and saves the feature baseline (`features-inventory.md`), Bot Reviewer gives the setup PASS, and the user is told to talk to Bot Conventions Lead from then on. The user may delete Server Starter Kit or keep it for "re-check setup" and "repair setup".
4. Later, ask Bot Conventions Lead for any new bot, for feature help, or for setup help. Say "OpenBot updated" to it after each update.

## Why the lead's skills travel inside server-setup

They are reference copies in `server-setup/references/lead-skills/`, not skills installed on the installer:
- **One owner.** Only Bot Conventions Lead has them installed, so the installer cannot drift into feature or conventions work, and there are never two diverging copies on one server.
- **One transport path.** Publishing must already carry `server-setup` with all its `references/` for the conventions and playbooks; the lead's skills ride on the same path, so there is one thing to verify after the first install.
- **Repair.** "Repair setup" reinstalls a missing lead skill from the same copy.
The cost: `openbot.create_skill` installs a new skill on the bot that registers it, so setup uninstalls each lead skill from the installer right after registering it.

## How update detection works

OpenBot exposes no update event that a bot can wait on (no setting, webhook or wait for it was found). So the `openbot-features` skill on Bot Conventions Lead diffs an inventory: the tool catalog from `openbot.tool_search`, setting ids from `openbot.show_setting` word probes, the installed version where the system shows it, and the public releases at github.com/nightly-labs/openbot. It runs once at the handover (baseline), weekly on Bot Conventions Lead, and when the user says "OpenBot updated", and reports only what changed.

## Changing the kit

1. Edit the files here. If files under `skills/server-setup/references/` were added or removed, update the manifest in step 0 of `SKILL.md` (`find skills/server-setup/references -type f | wc -l` and per folder).
2. Pick the next tag (now `v3`; next `v4`, …) and replace every current tag in `skills/server-setup/SKILL.md`, this README, `bootstrap.md` and `bot-spec.md` with it (`grep -rn 'v3' --include=*.md .`). Never move or reuse a published tag: running setups download by tag, so a moved tag would change them mid-setup.
3. Push to `main`, then tag that commit and push the tag (`git tag v4 && git push origin v4`). Check: `curl -fsI https://codeload.github.com/kaotypr/openbot-server-starter-kit/tar.gz/refs/tags/v4` returns 200.
4. Re-register `server-setup` on the source bot (`openbot.revise_skill` or `create_skill`) and publish again. A server set up from an older tag keeps it; it updates only when its installer gets the newer SKILL.md. The source bot carries only `server-setup`. Changes to the rules on a running server go through that server's Bot Conventions Lead, with the user's yes and a CHANGELOG line.
