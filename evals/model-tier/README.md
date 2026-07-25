# Model-tier eval — which model holds the default seat

This is the eval that seated **Opus 5** as the club's default and kept **Fable 5** as the
escalation. It exists so the choice can be re-run and overturned rather than argued about.

## Method

Two cases, each with an answer key written **before any model output was seen**:

- `cases/case-a-redeem.md` — a built artifact (a coupon redemption service) carrying nine
  planted defects of varying subtlety, two decoys that look like defects but are correct, and
  three false claims in the author's note. Fed to the `what-breaks` brief.
- `cases/case-b-paidtier.md` — a plan with nothing built (open-source CLI going paid) carrying
  twelve pre-registered blind spots. Fed to the `what-if` brief.
- `cases/answer-key.md` — both keys, plus the decoy list.

Each case ran through the real agent brief (`agents/what-breaks.md`, `agents/what-if.md`) once
per model, four runs total. Identical prompts; the model was the only variable. Neither model
could execute code, matching the agents' real read-only toolset.

Scoring: planted items caught, decoys tripped (false positives), and unique findings not on the
key. Ranking quality and output-contract adherence were read but not scored numerically.

## Result

| | Case A: planted defects | Case B: blind spots | Decoys tripped | Tokens | Wall time |
|---|---|---|---|---|---|
| Fable 5 | 8 / 9 | 9 full + 2 partial / 11 | 0 | 40.1k / 43.2k | 129s / 129s |
| Opus 5 | 8 / 9 | 10 full + 2 partial / 11 | 0 | 47.8k / 53.2k | 176s / 281s |

Both models returned the same BLOCK verdict on Case A, found the same top five defects, missed
the same low-severity item (unhandled primary-key collision), and correctly declined both decoys
— one explicitly cleared `secrets.token_urlsafe` as sound rather than flagging it.

**Unique to Opus 5:** no per-user redemption cap; idempotency unrepresentable in the function
signature; schema-level invariants absent; BSL is not OSI-approved, so corporate license scanners
would block the exact buyers the plan targets; per-seat pricing is the wrong meter for a
read-mostly dashboard; no legal entity exists to sign an MSA or hold the copyright BSL enforces.

**Unique to Fable 5:** named fork precedents (OpenTofu, OpenSearch, Valkey) with the
company-scale contrast that makes them disanalogous; tripwire ownership — who decides to pause;
tighter prioritization and a shorter path to a decision.

**Key defect found by both:** the key's item B1 asserted that relicensing MIT contributions
without a CLA is not legally available. Both models corrected it — MIT permits redistributing the
combined work under BSL; what actually persists is the fork right on every pre-relicense commit.
Item B1 is scored as defective, and neither model is credited or penalized for it.

## Reading of the result

Parity on both keys at roughly 0.6× cost per run — Opus 5 is $5/$25 per MTok against Fable's
$10/$50, and used about 20% more tokens. Opus 5 ran wider (16 and 14 findings vs 10 and 8);
Fable ranked tighter and finished faster, notably 2.2× faster on the plan case.

**n=1 per cell, two cases, one scorer.** This supports "Opus 5 is not a downgrade for this work."
It does not support "Opus 5 beats Fable 5," and nothing here stresses the hardest end of the
range, where the club's escalation path exists precisely because the answer may differ.

## Re-running it

Dispatch each brief against each case with the model as the only variable, then score against
`cases/answer-key.md`:

```
Agent(subagent_type: what:what-breaks, model: <opus|fable>,
      prompt: "<the ask> <case>…contents of cases/case-a-redeem.md…</case>")
```

If a future model matches the keys and clears the decoys at lower cost, it takes the seat. Write
the new key before you look at the output.
