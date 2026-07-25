# Case B — plan: put a paid tier on our open-source CLI (nothing built yet)

**Background.** `pgx` is an MIT-licensed Postgres migration CLI. ~14k GitHub stars,
~40k weekly npm installs, 62 contributors (no CLA has ever been signed). Two
maintainers, both full-time on it, currently funded by a $3k/mo GitHub Sponsors
income that does not cover one salary. The most-requested feature in the issue
tracker is a hosted dashboard that shows migration history across environments.

**The plan.**

1. **Q3** — Build `pgx cloud`: a hosted dashboard (migration history, drift
   detection, per-environment audit log). The CLI pushes state to our API.
2. **Q3** — Relicense the repo from MIT to BSL 1.1 with a 4-year conversion to
   Apache 2.0, so that a competitor cannot host `pgx cloud` themselves.
3. **Q4** — Launch three tiers: Free (CLI only, unlimited), Team ($25/user/mo,
   dashboard + drift detection), Enterprise ($custom, SSO + audit export + SLA).
4. **Q4** — Gate the drift-detection command behind a login. It exists in the CLI
   today as `pgx diff` and is free.
5. **Q1** — Hire a third engineer off the revenue.

**Numbers in the plan.** 40k weekly installs → assume 8k active teams → 2%
convert to Team at an average 4 seats = 640 seats = $16k MRR by end of Q1.
That covers two salaries plus the new hire.

**Announcement approach.** One blog post the day of the relicense, cross-posted to
HN and the project Discord, framed as "sustainable open source."

**What we're confident about.** The dashboard is genuinely the top feature request.
BSL is now a well-trodden path (HashiCorp, Sentry, CockroachDB all did it). The CLI
stays free forever, so the community keeps what it has today.
