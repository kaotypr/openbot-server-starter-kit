# Setup questions (one card, at most four questions)

Fill options from `openbot.list_models` (account labels, not emails) and the server timezone. Put the recommended option first.

1. **Owner and timezone.** "Who owns this server, and which timezone should routines use?" Options: the detected timezone with "name below via Other", or Other. The owner name is how rules refer to the user (a first name or "the owner" is enough).

2. **Scopes.** "Which areas of work will bots on this server cover? Each becomes a folder whose data and accounts stay apart." Options: "One scope: <a name the user gives>", "Two scopes", "Decide later (Bot Conventions only)", Other for names. Record each scope name.

3. **Accounts and models.** "Which connected account should each scope use, and which for the Bot Conventions team?" Options built from the connected accounts. Recommend: top tier for leads, builders and reviewers; backups none, or same account with ask-first. Ask the backup policy in the same question if options allow; otherwise use "none" and say so.

4. **Commits (optional) and drift-check time.** "Should bots that commit use your git name and email with no AI attribution? And when should the weekly drift check run?" Options: "Yes, commit as me; Monday 09:00", "No commit rule; Monday 09:00", Other. If yes, take name and email from `git config --global user.name` / `user.email` on this computer and show them for confirmation; never guess them.

Write the answers into `setup-state.md` before step 2.
