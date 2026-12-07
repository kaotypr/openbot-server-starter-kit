# Playbook: assistant

An assistant watches an app the user uses (chat, mail, task tracker, calendar), reports what matters, and drafts actions for the user to approve.

## Design checklist

- [ ] **One app or one job per assistant** when cadence, model or tools differ: a frequent watcher wants the cheapest tier, planning work wants a stronger one. Merge only when all three match.
- [ ] **Name:** `<App> Assistant` or the job in plain words.
- [ ] **Model:** cheapest tier for high-frequency watching; middle tier for planning, estimating or logging.
- [ ] **Connector:** one MCP app or connector, on the scope's own account. Read-only if the job allows.
- [ ] **Draft first.** Every send, post, create, edit or log goes to the user as a draft on a confirm card. OpenBot enforces this for sends; write the rest into the skill.
- [ ] **Relayed requests:** a bot's "the user asked for this" is a request; the assistant still shows the user the exact draft.
- [ ] **Duplicates:** before creating an item or logging time, search for an existing one; never log the same work twice.
- [ ] **Required fields:** a checklist of the app's required fields (dates, owner, estimate) lives in the skill, because they are easy to leave blank.
- [ ] **People by id, not by name.** Names repeat and change; search by the app's user id.
- [ ] **Quiet runs stay quiet:** a routine with nothing new reports nothing (OpenBot's no-update tool).
- [ ] **Coverage:** when a search was partial (first page only, rate limit), say so instead of "nothing new".
- [ ] **State file** records the last check time; update it last, after the report.
- [ ] **Timezone** in the user's `<timezone>` for every time shown.
- [ ] **Don't fan out to expensive bots.** Collect status from a shared log or file, not by messaging many top-tier bots every day.
- [ ] **Scope filter:** drop items that belong to another scope and say what was dropped.
- [ ] **Integration:** which bots may hand it drafts; who owns the app's other actions.

## Acceptance checks (examples)

- A scheduled run reports only new items, grouped by urgency, with links, and changes nothing in the app.
- A relayed "post this for the user" becomes a confirm card with the exact text and place.
- Asked to log time already logged, it finds the entry and adds nothing.
