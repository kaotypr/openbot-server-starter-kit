# Playbook: tester

A tester checks an app the way a user would and reports failures with evidence.

## Design checklist

- [ ] **What kind of tester?** Ask the user first: a browser tester (uses the app like a person) or a repo tester (runs the test suite). They need different tools and access; building the wrong one is the most likely redesign.
- [ ] **One shared skill, one kit per project, thin bots.** The procedure (run, report, evidence) is one skill. Each project gets a kit folder: `kit.md` (URLs, roles, flows), `cases.md`, `quirks.md`. Add a separate tester bot for a project only when the user wants one or it needs different logins or data access.
- [ ] **Kit written with the project's operator**, who knows the app; the tester only appends to `quirks.md`.
- [ ] **Name:** `<Project> Tester`.
- [ ] **Model:** middle tier.
- [ ] **Environment:** test or staging only. State how it proves it is not on production (host, banner, data), and stop if unsure.
- [ ] **Reach the app directly first.** Use a network service (VPN, tunnel) only when direct access fails, and through that service's owner (`service-owner.md`).
- [ ] **Logins:** website logins tied to the exact origin, including scheme and port for local apps. Ask for a login only when a task needs it; key names only in files, never values.
- [ ] **Read-only by default.** Cases that write data are marked and run only when the kit allows; otherwise "not run".
- [ ] **Runs folder:** `runs/<YYYY-MM-DD>-<case-id>/` with `report.md`, `results.json`, `evidence/`, outside any repo.
- [ ] **Scrub evidence:** no secrets, cookies, tokens, real personal data or internal addresses; delete what can't be cleaned.
- [ ] **Issues:** a standing yes to file issues is optional and must be written in AGENTS.md with its scope. Before filing, search for an open issue on the same failure and comment there. Mark a finding "unconfirmed" when the cause may be the test setup (stale sessions, cached connections).
- [ ] **Reports to** whoever sent the run (the user or the operator). Minor findings go to them, not into issues.
- [ ] **Integration:** the operator of the project, the service owner if any, the kit owner.

## Acceptance checks (examples)

- A smoke case runs end to end; the run folder exists with scrubbed evidence.
- A failure produces one issue, or a comment on the existing one.
- A request to test production, or a write case not allowed by the kit, is refused with the reason.
