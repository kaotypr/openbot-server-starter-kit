# Bot Conventions team: why three bots

The reasoning behind the starter kit's team shape, from public sources only. Labels: [S] stated by the source; [I] inference for this kit. Sources were accessed in December 2026; "abstract only" marks partial reads.

## Recommendation

| Bot | Tier | Does |
|---|---|---|
| Bot Conventions Lead | top | The user's single contact. Sketches each bot with the user, writes the brief with sub-agents for research, owns the rules and the registry. |
| Bot Reviewer | top | Independent PASS/FIX on every brief and every built bot; weekly drift check; evals. Never writes briefs or builds. |
| Bot Builder | top | Builds every kind of bot end to end, including integration edits, and reads everything back. |

Server Starter Kit is not a fourth team member: it is the installer. It creates these three bots, hands over to the lead and afterwards only re-checks or repairs the setup, so the rules have one owner [I].

A different model family for the reviewer than for the builder is optional; it can lower self-preference bias [I, from source 10].

## Shapes compared

| | Lean | Three bots | Role per step |
|---|---|---|---|
| Bots | Lead + Builder | Lead, Reviewer, Builder | Lead, Researcher, Reviewer, one builder per bot type |
| Who writes the brief | Lead | Lead (+ sub-agents) | Researcher |
| Independent review | — | ✓ | ✓ |
| One bot owns a build end to end | ✓ | ✓ | — |
| Handoffs per new bot | ~2 | ~4 | 6 or more |
| Within "3 focused teammates" (source 5) | ✓ | ✓ | — |

## Why these three [I]

- **Building one bot is sequential work in one context:** brief, instructions, settings, skills, read-back, integration edits. Splitting it by role loses detail at each handoff (sources 3, 5, 6, 9). So one builder owns a build, and bot types differ by playbook and skill, not by builder.
- **Research is breadth-first and parallel** (model ids, vendor docs, existing bots). That is where multiple agents help (source 1), and it fits sub-agents that return a short summary (sources 2, 4) better than a standing bot that hands a brief across.
- **Independent verification is the best-supported extra role** (sources 3, 8, 9). Self-correction without outside feedback does not help (source 10), so the reviewer must not review its own work, and it needs concrete criteria (AGENTS.md, playbooks, evals) to avoid shallow passes (sources 3, 8).
- **Confirm direction before deep review.** Review catches rule breaches well; it can't tell whether the design is what the user wanted. A five-line sketch to the user first saves hardening designs the user would drop [I].
- **Start small** (sources 6, 7): add a fourth bot only on evidence, such as repeated parallel builds or research the lead's sub-agents can't hold; not for a role taxonomy.

## Sources

1. Anthropic, "How we built our multi-agent research system", 2025-06-13. [S] Multi-agent beat a single agent by 90.2% on breadth-first research and used about 15× the tokens of chat; "most coding tasks involve fewer truly parallelizable tasks than research". https://www.anthropic.com/engineering/multi-agent-research-system
2. Anthropic, "Effective context engineering for AI agents", 2025-09-29. [S] Sub-agents work in clean contexts and return condensed summaries; recall falls as context grows. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
3. Anthropic, "Building multi-agent systems: when and how to use them", 2026-01-23. [S] Multi-agent uses 3–10× the tokens; decompose by context, not by role; "an agent handling a feature should also handle its tests"; verifiers' main failure is shallow passes. https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them
4. Claude Code docs, Subagents (undated). [S] Use a subagent when "the work is self-contained and can return a summary". https://code.claude.com/docs/en/sub-agents
5. Claude Code docs, Agent teams (undated). [S] "Start with 3-5 teammates… Three focused teammates often outperform five scattered ones"; sequential or same-file work suits one session or subagents. https://code.claude.com/docs/en/agent-teams
6. Anthropic, "Building effective agents", 2024-12-19. [S] Find "the simplest solution possible"; add complexity only when it "demonstrably improves outcomes". https://www.anthropic.com/engineering/building-effective-agents
7. OpenAI, "A practical guide to building agents" (2025). [S] "maximize a single agent's capabilities first"; split only for complex logic or overlapping tools. https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/
8. Cemri et al., "Why Do Multi-Agent LLM Systems Fail?" (MAST), arXiv 2503.13657, 2025 (partial read). [S] 14 failure modes, about a quarter in verification; "many existing verifiers perform only superficial checks".
9. Cognition, "Don't Build Multi-Agents", 2025-06-12. [S] Parallel actors make conflicting implicit decisions; subagents are fine for well-defined questions. https://cognition.com/blog/dont-build-multi-agents
10. Huang et al., "Large Language Models Cannot Self-Correct Reasoning Yet", ICLR 2024, arXiv 2310.01798 (abstract only). [S] Without external feedback, self-correction does not help and can hurt. See also Zheng et al., "Judging LLM-as-a-Judge", NeurIPS 2023, arXiv 2306.05685 (abstract only): known self-enhancement bias in model judges.
11. Kim et al., "Towards a Science of Scaling Agent Systems", arXiv 2512.08296, 2025 (partial read). [S] Results range from large gains to large losses versus a single agent; per-agent capacity becomes thin beyond 3–4 agents; centrally verified systems amplify errors far less than independent agents.
