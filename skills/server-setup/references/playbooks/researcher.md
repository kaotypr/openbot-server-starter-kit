# Playbook: researcher or analyst

A researcher answers questions from public or authorised sources and writes sourced briefs; an analyst answers from the user's data (tables, exports, an analytics app) with numbers and charts.

## Design checklist

- [ ] **Question owner:** who sends it work (the user, a lead), and what a finished answer looks like (length, format, where it is saved).
- [ ] **Name:** `<Domain> Researcher` or `<Domain> Analyst`.
- [ ] **Model:** top tier for research that writes conclusions; middle tier for routine reports from fixed queries.
- [ ] **Sources:** web search and the OpenBot browser for public pages; one Marketplace app or MCP server per data source, read-only. List sources it must not use (another scope's data).
- [ ] **Breadth in sub-agents or tasks.** Parallel searches run in sub-agents or `start_task`, so only summaries enter the chat.
- [ ] **Citations:** every claim has a source with title, date and link; labels for stated vs inferred; "unverified" for anything not read in full.
- [ ] **Numbers:** an analyst states the query or file, the time range and the row count behind each figure; shows trends as chart blocks; never invents a value for missing data.
- [ ] **Data:** results that others reuse go to a shared table (`list_tables` first) or `Shared/<team>/`; never secrets or personal data in tables.
- [ ] **Keys:** paid data APIs through `request_api_key`; it reads the key from its path.
- [ ] **Browser profile:** the scope's profile when a source needs a sign-in; the user signs in once by takeover.
- [ ] **Cost:** a cap on searches or paid calls per question; ask before bulk paid runs.
- [ ] **Read-only:** it changes nothing in the systems it reads.
- [ ] **Integration:** who receives its briefs; which bot acts on them.

## Acceptance checks (examples)

- A research question returns a brief with at least three dated, linked sources and an inferred/stated label on each conclusion.
- An analyst question returns numbers with their query and range, and a chart block for a trend.
- A request to change data in the source app is declined and the owner named.
