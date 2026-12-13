# agent-use-case-triage

Agent skill that decides whether a proposed AI agent use case should be built. Scores 15 technical, commercial and readiness questions with a script and returns Build, Delay, Redirect or Backlog, with next steps and a ranked backlog. Based on Anthropic's forward-deployed intake method. Judges only; never builds, deploys or sends. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/agent-use-case-triage
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/agent-use-case-triage

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). It needs `python3` (standard library only) for the scoring script.

Check it loaded: the skill `agent-use-case-triage` appears in your agent's skill list.

## Ask it things like

- "Should we build an agent for our invoice dispute emails? There is a written policy and finance reviews every reply."
- "The business units sent us 12 agent ideas. Which do we build first?"
- "Is claims triage actually agent-shaped, or is it just rules?"
- "Go or no-go: we want an agent for contract review but nobody has signed off on data access."

## What it does

1. Frames the case in three one-liners: trigger, inputs, what done looks like.
2. Checks the simpler options first: an existing product, plain code, an ML model or one API call.
3. Asks 15 questions in three batches: five on technical fit, five on commercial fit, five on build readiness. Unanswered questions stay `unknown`; it never fills them in.
4. Runs `scripts/triage.py`, which scores each axis out of 10 and returns one verdict per case:

| Verdict | Means |
| --- | --- |
| Build | Agent-shaped and ready. Moves on to discovery and design |
| Delay | Agent-shaped, not ready. Stays on the roadmap while the gaps close |
| Redirect | Not agent-shaped, ready. Use the simpler tool |
| Backlog | Not agent-shaped, not ready. Revisit as models and readiness change |

5. Reports the verdict, both scores, each blocker, each `no` answer and the next steps. For a backlog it gives a ranked list first.

Try the script on the bundled example: `python3 scripts/triage.py references/example-cases.json`.

## What it does not do

- Design or build the agent, write its prompts or tools. It stops at the verdict. `references/next-steps.md` is a short map of what comes after.
- Audit an agent that already exists: use `agent-audit`.
- Plan a solo operator's first AI team: use `ai-team-blueprint`.
- Build evals for a live loop: use `skill-eval-suite`.
- Decide business strategy: use `strategy-memo`.
- Start a build, file access requests, book time or message anyone.

## Credit

The two checkpoints (is it agent-shaped, is it ready to build), the question lists and the four routes come from [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), a Notes from the Field article written by Abby Sticha with Anthropic's forward deployed engineering team. This skill restates the first step in its own words. The 0 to 2 scoring, the threshold of 7 out of 10 on each axis, the two hard stops and the script are this skill's own rules, not the article's. This is an unofficial reading and is not affiliated with or endorsed by Anthropic.

## Nearby skills

Other repos triage support tickets or incidents with an agent (for example `converra/agent-triage` diagnoses agents in production). This one is about the step before any build: whether a use case should be an agent at all. No GitHub repo, skills.sh listing or ClawHub skill used the exact slug `agent-use-case-triage` when this was checked on 9 Dec 2026.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, procedure and pre-send checklist |
| `references/checklist.md` | The 15 questions, the evidence each `yes` needs, how scoring works |
| `references/next-steps.md` | What the source article describes after a Build verdict |
| `references/example-cases.json` | Three worked cases: a Build, a Delay and a Redirect |
| `references/trigger-cases.md` | Should-trigger and should-not-trigger cases |
| `scripts/triage.py` | Offline scoring and ranking: `python3 scripts/triage.py cases.json` |
| `scripts/test_triage.py` | Self-check: `python3 -I scripts/test_triage.py` |
| `evals/evals.json` | Nine eval prompts |

## Test results (0.1.0)

- Script self-check: 36 tests pass (`python3 -I scripts/test_triage.py`).
- `check_skill.py`: 0 fail, 1 warn (PyYAML not installed; 920 description characters, 77 body lines).
- Trigger cases: 12 reviewed by hand from the description, 0 executed in a live agent session.

## Licence

MIT-0. See `LICENSE`.

Part of [Skillsmith](https://skillsmith.tech).
