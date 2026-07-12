# what

Four skills for interrogating your work — each one a different question, each backed by a fresh-context Fable 5 agent that does the thinking and returns only the distilled result. The deliberation stays out of your main context; you get the answer.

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

Each skill dispatches one Fable 5 agent (`fable` model, read-only tools) and relays its result verbatim.

## License

MIT — see [LICENSE](LICENSE).
