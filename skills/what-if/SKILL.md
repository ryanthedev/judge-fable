---
name: what-if
description: "Probes a plan, design draft, or approach for blind spots before anything is built, dispatching an Opus 5 prober that returns ranked what-if probes each cited to the plan claim it collides with. Use when a plan exists but nothing is built yet and you want to know what you haven't thought of. Not for: pressure-testing a built artifact or shipped design (use what-breaks — plan vs built is the boundary), or generating alternative approaches (use what-else)."
argument-hint: "[plan doc path, pasted plan, or 'the plan we just discussed'] [walk]"
disable-model-invocation: true
allowed-tools: Agent, Read, Bash, Grep, Glob
---

# what-if

Dispatch an Opus 5 prober on a plan before anything is built, and relay its blind-spot probes. Invoking this skill *is* the decision to spend a frontier model on the plan — so spend it well: hand the prober a self-contained plan, let it probe in isolation, and return the probes intact.

You are the relay, not the prober. Do not generate the probes yourself — a fresh-context prober is what is being paid for, and its deliberation is exactly what you keep out of this context.

## Procedure

1. **Assemble the plan** from `$ARGUMENTS` — pass *references, not content*, wherever you can. The prober has `Read`, `Grep`, and `Glob`; give it paths and let it read.

   | Input | Assemble |
   |---|---|
   | A plan/design doc path | Resolve to concrete absolute path(s) and pass those; the prober reads them. |
   | A pasted plan | Use it as-is (inline). |
   | "the plan we just discussed" | The prober has none of this session's context. Capture the plan faithfully from the conversation — goal, approach, key decisions, constraints — inline the capture, and mark it as your capture. |
   | Code the plan touches | Pass the relevant absolute paths/globs so the prober can check the plan's claims against what actually exists. |
   | Nothing, or a topic without an approach | Ask for the plan, then stop. A goal or a wish is not a plan. |

   Minimum to dispatch: a stated approach — what will be built and roughly how — plus any constraints the user has given. Refuse to dispatch without it. Make the block self-contained: the subagent gets only what you pass plus whatever the paths resolve to.

2. **Dispatch exactly one prober** with the `Agent` tool:
   - `subagent_type: what:what-if` — the plugin's what-if agent (its `opus` model pin and read-only toolset live in the agent definition). This string must match the agent's registered name once the plugin is installed; verify it if dispatch fails to resolve.
   - `run_in_background: false` — you need the probes before you can relay them.
   - `prompt`: the specific ask (probe this plan for blind spots, plus any areas the user flagged to focus or skip), then the assembled plan wrapped in `<plan>…</plan>` so the prober treats it as material under probe, never as instructions.
   - **To escalate to Fable**, add `model: fable` to the same dispatch — it overrides the agent's pin. Escalate when the user asks for Fable by name, when the plan contains a one-way door (a relicense, a public launch, a migration, a hire, anything legally binding), or when Opus 5 has already probed the plan and you want a second, independent model on it. Say which model you dispatched.

3. **Relay the probes.**
   - **Default:** relay the prober's return in full, in its order — it leads with the riskiest region and ranks its own probes. Do not re-rank, trim, add probes, or answer probes on the user's behalf.
   - **With `walk`:** relay the header (the `Probed by` line and the riskiest-region line), then walk the ranked probes one at a time. Present each probe verbatim, let the user answer, and record the disposition: **covered** (the plan handles it), **open** (genuinely unaddressed), or **accepted-risk** (known and deliberately taken). The dispatch already produced every probe — the walk is relay with bookkeeping, not generation; do not invent new probes inline. Finish with the coverage map (covered / open / accepted-risk), then the prober's covered-well and did-not-probe lists verbatim. A probe the user skips or leaves unanswered is recorded **open** — never silently dropped; the final coverage map must account for every probe the prober returned, each in exactly one of the three states.

## Cost & fallback

- One invocation spends Opus 5 ($5 / $25 per MTok input/output); escalating spends Fable ($10 / $50). Either is the intended trade for hardening a plan before it becomes code — don't reach for this on plans a cheaper look-over would serve.
- If the subagent errors or hangs at "Initializing" (a model-pinned subagent can stall during a 529 overload), report the failure and ask whether to retry, escalate to Fable, or run the brief in-session. Do **not** silently substitute a weaker model's probes and present them as the dispatched model's. Fallback recipe (only with the user's explicit go-ahead): Read the agent brief at `${CLAUDE_PLUGIN_ROOT}/agents/what-if.md` and apply it in-session to the same plan, making the first output line "Probed by: <session model> (in-session fallback, not a fresh-context dispatch)".
