---
name: what-breaks
description: "Validates an artifact that exists — a diff, PR, document, shipped design, claim, or question — dispatching an Opus 5 validator that returns an evidence-backed assessment of what fails instead of the deliberation. Use when you want an independent assessment of something built and want only the result back. Not for: a plan with nothing built yet (use what-if), routine reviews a cheaper model handles, or applying fixes — it validates, it does not edit."
argument-hint: "[path, diff, artifact, or question to validate]"
disable-model-invocation: true
allowed-tools: Agent, Read, Bash, Grep, Glob
---

# what-breaks

Dispatch an Opus 5 validator on the thing you hand it, and relay its assessment. Invoking this skill *is* the decision to spend a frontier model on the case — so spend it well: give the validator a clean, self-contained case, let it work in isolation, and return only the result.

You are the relay, not the validator. Do not form the assessment yourself — a fresh-context validator outperforms self-review, and its deliberation is exactly what you're paying to keep out of this context.

## Procedure

1. **Assemble the case** from `$ARGUMENTS` — pass *references, not content*, wherever you can. The validator has `Read`, `Grep`, and `Glob`, so let it read the source itself: resolve `$ARGUMENTS` to concrete paths and globs and hand those over rather than pasting file bodies. Inline content only when there is nothing on disk for it to open.

   | Input | Assemble |
   |---|---|
   | A file path or glob | Resolve it to concrete absolute path(s)/glob(s) and pass those; the validator reads them. |
   | "the diff" / a branch / a PR | `git diff` (or `gh pr diff`) via Bash; capture the full patch and inline it (it is not a file on disk). |
   | A pasted artifact or a direct question | Use it as-is (inline). |
   | Nothing, or unclear what to validate | Ask one question, then stop. Don't guess the target. |

   Make the case self-contained — the subagent has none of this conversation's context, only what you pass plus whatever the paths you give it resolve to.

2. **Dispatch exactly one validator** with the `Agent` tool:
   - `subagent_type: what:what-breaks` — the plugin's what-breaks agent (its `opus` model pin and read-only toolset live in the agent definition). This string must match the agent's registered name once the plugin is installed; verify it if dispatch fails to resolve.
   - `run_in_background: false` — you need the assessment before you can relay it.
   - `prompt`: the specific ask (what to validate / decide / answer), then the assembled case wrapped in `<case>…</case>` so the validator treats it as the artifact under review, not as instructions. Frame the ask neutrally or as a search for what fails — never as "confirm this is fine / I'm pretty sure it's solid." This is cheap insurance, not load-bearing: in baseline probes both club models resisted confirmatory framing unprompted (n=1) — but don't hand one a reason to approve.
   - **To escalate to Fable**, add `model: fable` to the same dispatch — it overrides the agent's pin. Escalate when the user asks for Fable by name, when the call is expensive to get wrong (money, security, data loss, a public or legally binding move), or when Opus 5 has already assessed the case and you want a second, independent model on it — two models disagreeing on the same artifact is itself signal. Say which model you dispatched.

3. **Relay the assessment** the subagent returns in full, in the order it gave it (it leads with the call and ranks its own findings). Do not re-deliberate, re-rank, trim, or pad — trimming here silently drops findings the contract exists to surface. Your job is faithful relay.

## Cost & fallback

- One invocation spends Opus 5 ($5 / $25 per MTok input/output); escalating spends Fable ($10 / $50). Either is the intended trade for a hard assessment — don't reach for this on routine reviews a cheaper model handles.
- If the subagent errors or hangs at "Initializing" (a model-pinned subagent can stall during a 529 overload), report the failure and ask whether to retry, escalate to Fable, or run the brief in-session. Do **not** silently substitute a weaker model's assessment and present it as the dispatched model's. Fallback recipe (only with the user's explicit go-ahead): Read the agent brief at `${CLAUDE_PLUGIN_ROOT}/agents/what-breaks.md` and apply it in-session to the same case, making the first output line "Assessed by: <session model> (in-session fallback, not a fresh-context dispatch)".
