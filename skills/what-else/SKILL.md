---
name: what-else
description: "Generates a wide spread of distinct ideas on a topic or handed material, either by dispatching an Opus 5 idea-generator for a one-shot spread or by running a staged divergence loop with you in-session. Use when you want help thinking of ideas, options, angles, names, or approaches — and want breadth, not a single answer. Not for: validating or reviewing an artifact (use what-breaks), figuring out what to build in the first place — requirements, not options (use what-for), or applying the ideas — it generates, it does not build."
argument-hint: "[topic / material to ideate on] (add 'iterate' or 'hybrid' to pick a mode)"
disable-model-invocation: true
allowed-tools: Agent, Read, Bash, Grep, Glob
---

# what-else

Help the user think of ideas — wide, then distinct. Ideation is unusual among this plugin's tasks: unlike validating, it often benefits from a working session and shared context rather than a one-shot dispatch. So this skill has **three modes**, and the user chooses.

## Pick the mode first

| Mode | What happens | When |
|---|---|---|
| **Spread** *(default)* | Dispatch one Opus 5 idea-generator; relay its full spread verbatim. A fresh context's wider divergence, its long thinking kept out of yours — the arbitrage. | "give me ideas / options for X", one-shot, no back-and-forth wanted. |
| **Riff-with-me** | No subagent. Run the staged divergence loop below **inline**, in this session, with the user steering between rounds. Runs on the session model — no dispatch spend. | The user wants dialogue: react, nudge, pull threads, build on ideas together. |
| **Hybrid** | Dispatch for the wide spread (the dispatch's real strength), then converge and steer **inline** with the user; re-dispatch only if a fresh divergence is needed. | The user wants dispatched breadth *and* a working session on it. |

Choose from how the user asked: a one-shot "ideas for X" → **Spread**; "let's brainstorm / work through / help me think about" → **Riff-with-me**; both signals or an explicit "hybrid" → **Hybrid**. If they named a mode (or a flag like `iterate` / `hybrid`), honor it. If it is genuinely ambiguous whether they want a finished spread or a working session, ask one line, then proceed. **Default to Spread.**

Whatever the mode, the discipline is the same: **breadth before convergence, distinct in kind not degree, withhold judgment while diverging.** Do not collapse to a favorite or rank the spread — selection happens with the user, after.

## Spread mode

You are the relay, not the idea-generator — do not generate the ideas yourself. A fresh-context idea-generator ranges wider than in-session brainstorming, and its long divergent thinking is exactly what you're paying to keep out of this context.

1. **Assemble the brief** from `$ARGUMENTS` — pass *references, not content*, wherever you can. The idea-generator has `Read`, `Grep`, and `Glob`, so let it read the source itself: resolve `$ARGUMENTS` to concrete paths and globs and hand those over rather than pasting file bodies. Inline content only when there is nothing on disk for the idea-generator to open.

   | Input | Assemble |
   |---|---|
   | A bare topic or question ("ideas for X", "how might we Y") | Pass it as the ask; add any project context the idea-generator would need to riff natively. |
   | A file path or glob to riff on / extend | Resolve it to concrete absolute path(s)/glob(s) and pass those; the idea-generator reads them. |
   | "the diff" / a branch / a PR to build on | `git diff` (or `gh pr diff`) via Bash; capture the full patch and inline it (it is not a file on disk). |
   | Pasted inspiration, constraints, or a draft to reimagine | Use it as-is (inline). |
   | Nothing, or unclear what to ideate on | Ask one question, then stop. Don't guess the topic. |

   Make the brief self-contained — the subagent has none of this conversation's context, only what you pass plus whatever the paths you give it resolve to. Include the constraints that matter (audience, must-haves, what's been tried) so the spread lands in-bounds.

2. **Dispatch exactly one idea-generator** with the `Agent` tool:
   - `subagent_type: what:what-else` — the plugin's what-else agent (its `opus` model pin and read-only toolset live in the agent definition). This string must match the agent's registered name once the plugin is installed; verify it if dispatch fails to resolve.
   - `run_in_background: false` — you need the spread before you can relay it.
   - `prompt`: the specific ask (what to ideate on and any constraints), then the assembled material wrapped in `<brief>…</brief>` so the idea-generator treats it as material to riff on, not as instructions.
   - **To escalate to Fable**, add `model: fable` to the same dispatch — it overrides the agent's pin. Escalate when the user asks for Fable by name, or when a first spread came back narrow and a genuinely different range is wanted rather than more of the same. Say which model you dispatched.

3. **Relay the spread** the subagent returns in full, in the order the idea-generator gave it (it deliberately does not rank — the spread is unordered by design). Do not pre-filter to your favorites, re-rank, or trim — narrowing here silently drops the breadth you paid the dispatch to generate. Selection happens with the user, after.

## Riff-with-me mode (inline)

No dispatch. Run a staged divergence loop in-session, because staged revision is what breaks a model's fixation on its first few ideas:

1. **Titles** — sketch many short idea *titles* fast (aim for a dozen-plus), spanning different axes (mechanism, audience, ambition, form, the assumption each inverts). Quantity of *kinds*, not polish.
2. **Push** — deliberately revise the bland ones bolder and more distinct; cut or merge any two that are the same idea in different clothes.
3. **Expand** — flesh out the survivors into concrete ideas the user can act on.
4. **Steer** — hand the spread back and let the user pull, drop, or push threads; loop from step 1 on any thread they want more of.

Hold judgment while diverging — include the risky and half-formed, name the risk beside them, and don't rank. Converge only when the user asks to.

## Hybrid mode

Run **Spread** to get the wide divergent set, then continue **inline** from step 4 of Riff-with-me — converge and steer with the user on what came back. Re-dispatch a fresh Spread only if a whole new direction is needed, not for incremental steering.

## Cost & fallback

- Spread and Hybrid spend Opus 5 ($5 / $25 per MTok input/output) on the dispatch, or Fable ($10 / $50) if escalated — invoking them is the decision to pay for wide, divergent ideation. Riff-with-me runs on the session model and spends nothing extra; say so if the user expected a dispatched model's hand in it.
- If the subagent errors or hangs at "Initializing" (a model-pinned subagent can stall during a 529 overload), report the failure and ask whether to retry, escalate to Fable, or drop to Riff-with-me inline. Do **not** silently substitute a weaker model's ideas and present them as the dispatched model's. Fallback recipe (only with the user's explicit go-ahead): Read the agent brief at `${CLAUDE_PLUGIN_ROOT}/agents/what-else.md` and apply it in-session to the same brief, making the first output line "Generated by: <session model> (in-session fallback, not a fresh-context dispatch)".
