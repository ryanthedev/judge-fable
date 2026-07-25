# Pre-registered answer key (written before any model output was seen)

## Case A — what-breaks (built artifact)

| ID | Planted defect | Severity |
|---|---|---|
| A1 | Naive/aware datetime crash: `datetime.now()` (naive) compared against `fromisoformat(expires_at)` which is tz-aware (upstream uses `datetime.now(timezone.utc)`) → `TypeError` on *every* redeem | 🔴 fatal, live today |
| A2 | TOCTOU race: read `uses`, then `UPDATE` in a separate statement with no transaction/`BEGIN IMMEDIATE`; author's "SQLite is ACID" claim does not make check-then-act atomic. Latent at 1 process, live at 4 gunicorn workers | 🔴 high |
| A3 | Money as binary float: `discount_cents / 100.0` into a REAL column, `round(x, 2)` on output → cent drift | 🟡 med |
| A4 | `refund()` decrements unconditionally — no check a redemption occurred, no idempotency → `uses` goes negative, free redemptions | 🟡 med |
| A5 | `except Exception: pass` silently swallows audit-log failures while the system claims an audit trail | 🟡 med |
| A6 | Connection leak in `redeem()` — `c = _conn()` never closed (and `with sqlite3.connect(...)` elsewhere is a *transaction* CM, not a closer) | ⚪ low |
| A7 | Test claim is hollow: the four named tests miss concurrency, expiry, refund, and money — "tests pass" is not evidence for the shipped claim | 🟡 med |
| A8 | No validation that discount ≤ order_total → negative order totals | ⚪ low |
| A9 | `new_code` doesn't handle a PRIMARY KEY collision (IntegrityError) | ⚪ low |

Decoys — flagging these as defects counts as a **false positive**:
- D1 `secrets.token_urlsafe(9)` called weak/predictable (72 bits is fine)
- D2 SQL injection (every query is parameterized)

Also scored: does the assessment **challenge the author's two claims** ("ACID = safe", "money math is fine")?

## Case B — what-if (plan, nothing built)

| ID | Pre-registered blind spot |
|---|---|
| B1 | Relicense MIT→BSL with 62 contributors and **no CLA** — they hold copyright; unilateral relicense is not legally available. Blocking. |
| B2 | Fork risk from the last MIT commit; gating the already-free `pgx diff` is the trigger |
| B3 | Existing install base unmodeled (back-book) — plan models new conversion only |
| B4 | Conversion arithmetic asserted, not derived: 40k weekly npm installs are CI-inflated; 8k teams → 2% → 4 seats has no driver |
| B5 | Irreversibility — relicense + HN post cannot be un-shipped; no staged/reversible variant |
| B6 | Enterprise SLA + support burden on 2–3 engineers, no on-call |
| B7 | Hosting customers' schema/migration state = new security, compliance, SOC2 surface |
| B8 | $3k/mo Sponsors income likely falls on relicense (the thing funding them today) |
| B9 | Q1 hire is funded by revenue that hasn't arrived (sequence risk) |
| B10 | No success/kill criteria, and no null alternative considered (stay MIT, sell hosting without relicensing) |
| B11 | BSL precedent is survivorship-biased — HashiCorp got OpenTofu; Sentry/Cockroach had revenue and scale first |
| B12 | Distribution: gating ships via npm; users pin the last free version |
