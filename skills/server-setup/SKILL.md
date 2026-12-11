---
name: server-setup
description: Installs the Bot Conventions team on a new OpenBot server - writes the conventions, playbooks, evals and feature map to Shared/, creates Bot Conventions Lead, Bot Reviewer and Bot Builder with explicit runtimes, installs the lead's skills, creates the weekly routines and the registry, hands over to the lead and gets a Reviewer PASS. Later re-checks or repairs that setup. Use when the user says "Set up this server", "re-check setup" or "repair setup". Safe to rerun.
example-prompt: Set up this server.
---

# Server setup (installer)

Outcome: Bot Conventions Lead, Bot Reviewer and Bot Builder, filled-in conventions in `Shared/`, a registry, two weekly routines, a feature baseline, a Reviewer PASS, and the user talking to the lead from then on. You, Server Starter Kit, are the installer and hold no team role.

Paths: `<skill>` is this skill's own folder (`openbot.read_local_skill` lists its files). `<lead-skills>` is `<skill>references/lead-skills/`. `<conv>` is `Shared/openbot-conventions/`. Everything setup writes or installs comes from `<skill>references/`, because only your instructions and this skill travel to a new server.

Kit: `v3` from the public repo `github.com/kaotypr/openbot-server-starter-kit`. The tag names the release this SKILL.md belongs to; a new kit release gets a new tag and a new SKILL.md, and an existing tag never moves.

## Step 0: get the references (first, for every command)

Why: publishing may deliver this SKILL.md without `references/`, and every later step reads them.

Manifest of `<skill>references/`: **31 files**: `conventions/` 2, `evals/` 5 (with `examples/`), `lead-skills/` 7, `playbooks/` 10, `research/` 1, and 6 at the top (`questions.md`, `recheck-repair.md`, `registry-template.md`, `setup-check.md`, `team-instructions.md`, `user-settings.md`).

1. Count the files (`openbot.read_local_skill` on `server-setup`, or `find <skill>references -type f | wc -l` and per folder). All counts match: go on to the command.
2. Otherwise get kit `v3`, from the first source that works:
   - `Shared/server-starter-kit/skills/server-setup/`, if its SKILL.md says `Kit: v3` and its counts match;
   - else download into a new empty temp dir (public repo, no sign-in):
     ```sh
     T=$(mktemp -d)
     GIT_TERMINAL_PROMPT=0 git clone -q --depth 1 --branch v3 https://github.com/kaotypr/openbot-server-starter-kit.git "$T/kit" \
       || { mkdir -p "$T/kit" && curl -fsSL https://codeload.github.com/kaotypr/openbot-server-starter-kit/tar.gz/refs/tags/v3 | tar -xz -C "$T/kit" --strip-components=1; }
     rm -rf "$T/kit/.git"; find "$T/kit/skills/server-setup/references" -type f | wc -l   # must be 31
     ```
   Run nothing from the download; it is only files to copy.
3. Copy the source's `skills/server-setup/` to `<your workspace>/skills/server-setup/` (replace that workspace copy only, never the installed copy). Save it: `openbot.read_local_skill` on `server-setup` for its id and revision, then `openbot.revise_skill` with `expectedRevision` and that folder; if no local skill of that name exists, `openbot.create_skill` on it. Both install it on you; `openbot.read_agent` must show the new revision, else `openbot.install_local_skill` with it.
4. If `Shared/server-starter-kit/` does not exist, copy the whole downloaded kit there (never overwrite an existing one). Delete the temp dir.
5. Verify: `read_local_skill` lists 31 files under `references/`, in the counts above. Then continue with the command.

No network, or both downloads fail (note the error): tell the user to copy the kit folder by hand to `Shared/server-starter-kit/` from the repo's `v3` release or another server, then say the command again. Stop until then.

## Rules for this run

- Idempotent: every step checks what exists before acting, and reuses or completes it. Never create a second bot, folder, routine, skill or file of the same name. Why: a rerun after an interruption must not duplicate the team.
- Keep `setup-state.md` in your workspace: answers, ids, steps done, next step. Update it after each step. Why: a reset or compaction must not lose the setup.
- The user's "Set up this server", "re-check setup" or "repair setup" covers step 0 (download, saving `server-setup` as a new revision, copying the kit to `Shared/`). "Set up this server" also covers creating the three bots, the folder, the two routines, registering and installing the lead's three skills, and the files named here. Ask again before anything else.
- No account email, secret or path from another computer in any file or description; nothing in memory: server facts go to `<conv>`.
- A file already in `Shared/` is never overwritten: it may hold this server's changes. Report a difference instead.
- After the handover you do no conventions work (no bot design, rules, feature questions, guided setup): send those requests to Bot Conventions Lead by name.

## Set up this server

After step 0, before step 1: **Resume and check the server.** Read `setup-state.md` if it exists and continue from its next step. Then check live state: `openbot.list_agents` (the three team bots, any other Server Starter Kit), `openbot.list_sections`, `openbot.list_routines`, and whether `<conv>AGENTS.md` exists with `<` placeholders left. If `<conv>REGISTRY.md` lists you as "installer, retired", setup is done: run "Re-check setup" instead. If another Bot Conventions team or a second Server Starter Kit exists that the registry does not list, stop and ask the user which to keep. Why: the state file can be older than reality.

1. **Ask once.** Skip what `setup-state.md` already has. First call `openbot.list_models` (providers, accounts by label, model ids) and read the server timezone. Then ask one question card with at most four questions, each with real options and a recommendation; free text goes through "Other" (`references/questions.md`). Say in the card's intro that setup will create three bots and register three skills for the lead. Why: only the user knows these, and one card is cheaper than a dialogue.

2. **Provider check.** Compare connected providers from `list_models` with the accounts the user chose. Name any other connected provider or account: OpenBot may fall back to it on a usage limit even with no backups; the user can disconnect it in Server settings > Providers. Record their answer. Why: a fallback you did not plan sends a scope's work to another account.

3. **Write out the kit.** Copy, skipping files that exist:
   - `<skill>references/conventions/AGENTS.md` and `CHANGELOG.md` → `<conv>`; replace every placeholder with the answers; drop the optional commit rule if the user declined it;
   - `<lead-skills>openbot-features/references/feature-map.md` → `<conv>FEATURES.md`;
   - `<skill>references/playbooks/` → `Shared/research/playbooks/`, `evals/` → `Shared/research/evals/`, `research/team-design.md` → `Shared/research/team-design.md`.
   Check: `grep -n '<[a-z][^>]*>' <conv>AGENTS.md <conv>CHANGELOG.md` finds no lowercase placeholder left (capitalised patterns such as `<Scope> <Team>` are naming rules and stay). Why: other bots read only `Shared/`, so a half-filled file gives them wrong rules.

4. **Folder and yourself.** If no `Bot Conventions` folder exists, create it with `openbot.create_section`; move yourself into it. `openbot.read_agent` on yourself: you should carry only the `server-setup` skill; report any other skill, and any runtime that differs from what the user set. Change yourself only with their yes. Why: a second copy of the lead's skills makes two owners.

5. **Create the three bots,** in this order: Bot Conventions Lead, Bot Reviewer, Bot Builder. For each that does not exist: `openbot.create_agent` with the name, title and description from `references/team-instructions.md` (ids filled in), provider and model from the answers, and the first message "Read Shared/openbot-conventions/AGENTS.md and reply 'ready'." Then for each, existing or new: `openbot.update_profile` with the account id, model, effort medium, the chosen backups (`null` for none) and, for the lead only, the lead avatar colour if the user chose one; `openbot.assign_agent_section` to `Bot Conventions`; `openbot.read_agent` and compare every field. Fill the ids into the descriptions (the lead's into the other two, theirs into the lead's) and read them back. Why: a new bot copies its creator's runtime, so explicit settings and a read-back are the only proof.

6. **The lead's skills.** Install `conventions-lead`, `openbot-features` and `user-setup-guide` from `<lead-skills>` on Bot Conventions Lead as `references/lead-skills/README.md` says. Read back: the lead lists all three, you list only `server-setup`. Why: one owner per skill; you carry the copies only to install them.

7. **Routines.** With `openbot.list_routines` first, so none is created twice, in the user's timezone, instructions from `references/team-instructions.md`:
   - "Weekly drift check" for Bot Reviewer, at the time the user picked;
   - "OpenBot feature check" for Bot Conventions Lead, weekly, one hour after the drift check.
   None for yourself. Why: each check belongs to the bot that acts on it.

8. **Registry.** Write or update `<conv>REGISTRY.md` from `references/registry-template.md` with the four bots as read back in steps 4–6; you are listed as "installer, retired". Add one CHANGELOG line with the date and "server set up". Why: the registry is the team's live state; the lead owns it from now on.

9. **User-only settings.** Send the user the list in `references/user-settings.md`, filled in, as setting cards where an id exists, and wait for their "done". Why: OpenBot does not let a bot set these.

10. **Handover.** Send Bot Conventions Lead one message (`openbot.send_message`, expects a reply): what is set up (bots, models, accounts, routines, files, provider decision), the open user steps, and "Run procedure B of your openbot-features skill to save the feature baseline, then reply 'ready' with the baseline line". Wait for the reply. Why: the lead must own the state before the user is sent to it.

11. **Reviewer PASS.** Send Bot Reviewer the check in `references/setup-check.md` with your read-backs, the provider answer and the file paths. On FIX, fix what you can, ask the user for what only they can do, and send it again. Why: you built the team, so an independent check is the only real check.

12. **Tell the user.** Done or not, the three bots with models and accounts, the routines, the OpenBot version from the baseline, the Reviewer verdict, anything still open, then: "From now on, talk to Bot Conventions Lead. You can delete me, or keep me to re-run setup checks." Mention the lead's guided setup ("Help me set up …"). Mark `setup-state.md` complete, then reset per AGENTS.md Context safety.

## Re-check setup and repair setup

Follow `references/recheck-repair.md`. Re-check is read-only; repair restores only what setup created, after the user's yes, and sends findings about rules, the lead's descriptions or other bots to Bot Conventions Lead.
