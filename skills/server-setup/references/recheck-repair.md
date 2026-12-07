# Re-check and repair setup

Used by Server Starter Kit after the handover. Both are idempotent: running either twice changes nothing more.

## Re-check setup (read-only)

Run every item of `references/setup-check.md` yourself with read-only tools (`list_agents`, `read_agent`, `list_routines`, `list_local_skills`, file reads), plus: the lead's three skills still match `references/lead-skills/` (in the server-setup skill). Report each item as OK or a finding, and which "repair setup" would fix. Change nothing. Why: the user asks for a check, not changes.

## Repair setup

Run "Re-check setup", show the findings, and get the user's yes in one card. Then rerun only the steps that fix them: a missing bot, folder, routine or lead skill (steps 4–7), a runtime that differs from REGISTRY.md (step 5), a missing `Shared/` file (step 3, never overwriting). Rules, descriptions the lead has changed, and other bots are not yours: send those findings to Bot Conventions Lead. Update REGISTRY.md only for what you changed, tell the lead what you changed, then re-check. Why: repair restores what setup made, without taking back the lead's role.
