# The lead's skills: how they travel and get installed

These three folders are reference copies inside the installer's `server-setup` skill. They are installed on Bot Conventions Lead only, never on Server Starter Kit, so each skill has one owner on a server.

| Folder | Skill | For the lead |
|---|---|---|
| `conventions-lead/` | conventions-lead | The handover from the installer and the bot creation process |
| `openbot-features/` | openbot-features | Feature answers, capabilities for briefs, the update check |
| `user-setup-guide/` | user-setup-guide | Guided OpenBot setup with the user |

## Install (server-setup step 6; also "repair setup")

For each folder:
1. `openbot.list_local_skills`. If a skill of that name exists, compare its files (`openbot.read_local_skill`) with this folder. If they match, use it; if not, report the difference and skip this skill. Why: the library entry may hold this server's changes.
2. If none exists: copy the folder into your workspace as `lead-skills/<name>/` and call `openbot.create_skill` with that path. OpenBot registers skills only from the caller's workspace and only when the user asks: "Set up this server" (whose card names the three skills) or "repair setup" is that ask. If OpenBot refuses, ask one card ("Register the lead's skills conventions-lead, openbot-features and user-setup-guide?") and retry.
3. `create_skill` also installs the skill on you. Remove it from yourself: `openbot.uninstall_skill` with the skill id from your `openbot.read_agent`. The local library keeps it. Why: an installer holding the lead's skills is a second owner.
4. `openbot.install_local_skill` with the lead's agent id, the skill id and its revision.
5. Read back: the lead's `read_agent` lists the skill; yours does not.

## Update

Kit maintainers edit these folders, then revise `server-setup` on the source bot. On a running server, the lead's installed skills change only through Bot Conventions Lead's rule-change process (`conventions-lead` part C); "repair setup" reinstalls a missing skill but never replaces a changed one.
