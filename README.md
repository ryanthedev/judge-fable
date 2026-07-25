# what

Four skills for interrogating your work — each one a different question, each backed by a fresh-context Opus 5 agent that does the thinking and returns only the distilled result. The deliberation stays out of your main context; you get the answer.

They map to the arc of doing anything: **figure out what to build → think of options → stress the plan → check the result.**

| Skill | The question | What it does |
|---|---|---|
| **what-for** | "What am I really building?" | Interviews you to draw out the job, users, and constraints, then synthesizes a requirements picture. Runs *before* you design. |
| **what-else** | "What else could I do?" | Generates a wide spread of distinct ideas, options, angles, or names — breadth, not a single answer. Spread / riff-with-me / hybrid modes. |
| **what-if** | "What haven't I thought of?" | Takes a **plan** (not built yet) and probes it for blind spots, each cited to the plan claim it collides with. |
| **what-breaks** | "What makes this fail?" | Takes a **built** thing — code, a doc, a design, a claim — and pressure-tests it, returning an evidence-backed assessment of what fails. |

## Domain packs — it's not just for code

`what-if` and `what-breaks` interrogate against a domain-neutral **spine** (assumptions, null alternative, incentives, reversibility, success criteria, plus premortem / guide-word sweep / interaction methods) and then pull a **domain pack** on demand once they name what the material is:

- **code-software** — diffs, schemas, APIs, migrations, infra
- **research-analysis** — studies, experiments, surveys, datasets, A/B tests
- **writing-communication** — essays, emails, pitches, exec summaries, READMEs
- **product-business** — features, pricing, launches, roadmaps, churn
- **life-decisions** — job offers, relocations, negotiations, major purchases

Hand `what-breaks` an essay and it reaches for the writing pack; a job offer pulls life-decisions; a launch plan pulls product-business. Material that fits no pack falls back to the universal spine.

## Install

Via the Claude Code plugin marketplace, or load directly:

```bash
claude --plugin-dir /path/to/what
```

Then invoke a skill by name, e.g. `/what-breaks <path-or-artifact>`.

Each skill dispatches one Opus 5 agent (`opus` model, read-only tools) and relays its result verbatim.

## Who's in the club

Opus 5 holds the default seat; Fable 5 is the escalation. Add `model: fable` to any dispatch to escalate — worth it when the call is expensive to get wrong, when the plan contains a one-way door, or when you want a second independent model on a case Opus 5 has already seen. Two models disagreeing about the same artifact is itself a finding.

That default is measured, not assumed. `evals/model-tier/` holds the A/B that seated Opus 5: two cases with pre-registered answer keys — a built artifact carrying nine planted defects plus two decoys, and a plan carrying eleven pre-registered blind spots — run through the real agent briefs under both models.

| | Case A: planted defects | Case B: blind spots | Decoys tripped |
|---|---|---|---|
| **Fable 5** | 8 / 9 | 9 full + 2 partial / 11 | 0 |
| **Opus 5** | 8 / 9 | 10 full + 2 partial / 11 | 0 |

Parity on the keys at roughly 0.6× the cost per run ($5/$25 per MTok vs $10/$50, against ~20% more tokens). Both models missed the same low-severity item on Case A and cleared both decoys. Opus 5 returned more unique high-value findings on the plan case; Fable 5 ranked tighter and finished faster. **n=1 per cell** — enough to say Opus 5 is not a downgrade on this kind of work, not enough to say it wins on the hardest cases. Hence: default, with escalation one parameter away.

## License

MIT — see [LICENSE](LICENSE).
