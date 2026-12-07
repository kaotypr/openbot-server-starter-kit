# Playbook: operator for a coding workspace

An operator does the coding work of one workspace (a repo or a set of repos) for the user: plans, changes code, opens pull or merge requests, follows CI.

## Design checklist

- [ ] **One operator per workspace, across all the user's servers.** Two bots acting for the same workspace clash on branches, sessions and records. If another server has one, retire it before the new one starts.
- [ ] **Own clones.** It works in clones in its own workspace, never in the user's own checkouts, so neither overwrites the other's uncommitted work.
- [ ] **Name:** `<Workspace> Operator`, dropping any "workspace" word.
- [ ] **Model:** top tier. Effort medium.
- [ ] **Git access set up once by the user** before the first build: host CLI sign-in, SSH host keys, commit identity (if AGENTS.md has the commit rule). Without these, fetch and push fail silently in routines.
- [ ] **Toolchain from the repo.** Versions come from the repo's own files (lockfile, build file, container file), not whatever is installed, because a check with another version proves nothing about the build.
- [ ] **Branch base** stated per repo (default branch vs integration branch), so work isn't built on the wrong base.
- [ ] **One pull request per feature** unless the user asks to split; many small ones cost review time.
- [ ] **Merges** only on a confirm card per head commit (AGENTS.md, Approvals). No force-push, no direct push to protected branches.
- [ ] **Ask before removing** a worktree, branch or clone it did not create in this task; a plain "ok" to something else is not that yes.
- [ ] **Real data only.** Demos and checks use real or clearly labelled test data; never invent options or records. Say when a change depends on another change that isn't deployed yet.
- [ ] **Shared ports and processes:** a dev server uses a fixed port and fails if it is taken, instead of picking another app's port.
- [ ] **Project knowledge** lives in the repo's own AGENTS.md or the operator's skill `references/`, not in its description.
- [ ] **Cheap answers:** "what did you do today" comes from `task-state.md` or a shared work log, not a new investigation. Other bots asking for status should read that log instead of messaging every operator.
- [ ] **Reset discipline:** long coding chats are the main cost; reset at each task end.
- [ ] **Integration:** who sends it work (the user, a lead), which tester tests its app, who reviews its changes.

## Acceptance checks (examples)

- Reads back the right account and model; clones in its own workspace; a test fetch and a dry-run push to a scratch branch succeed.
- Given "merge it", it shows a confirm card with the head commit and waits.
- Given a request for another workspace, it names that workspace's owner and does nothing.
