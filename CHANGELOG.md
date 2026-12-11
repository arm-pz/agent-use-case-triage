# Changelog

## 0.1.0 (2026-12-09)

- Initial release. Triages a candidate AI agent use case (or a backlog of them) with the source article's two checkpoints: is it agent-shaped, is it ready to build. Returns Build, Delay, Redirect or Backlog, with blockers, next steps and a ranked list. Judges only; never builds, deploys or contacts anyone.
- Source credit: Abby Sticha and Anthropic's forward deployed engineering team, https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents, restated in our own words. Unofficial; not affiliated with Anthropic.
- `scripts/triage.py` scores 15 questions (0 to 2 each), needs 7 of 10 on both axes plus no hard stop to count as agent-shaped, and never guesses an unanswered question. The scoring, threshold and hard stops (`judgment=no`, `business_value=no`, a simpler option) are this skill's own rules.
- Overlap check done against Skillsmith skills: complements `agent-audit`, `ai-team-blueprint`, `skill-eval-suite`, `strategy-memo` and `crash-test`; none of them triages whether a use case should be an agent or is ready to build.
- Tests: 36 script tests pass; `check_skill.py` 0 fail, 1 warn (PyYAML not installed); 12 trigger cases reviewed by hand, not executed in a live session; 9 eval prompts in `evals/evals.json`.
