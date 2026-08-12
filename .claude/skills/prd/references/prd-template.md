# PRD template

`> guidance` blocks are for you, not the reader — delete them from the final doc. Delete sections that don't apply; keep Non-goals and Open questions even when short, they're what readers look for first.

---

# [Feature name]

| | |
|---|---|
| **Status** | Draft / In review / Approved / Shipped |
| **Author** | |
| **Stakeholders** | eng lead, design, whoever must say yes |
| **Target date** | date/quarter + Hard / Soft / None (detail in §8) |

## 1. Summary
> 3-5 sentences, written last: problem, for whom, what we're doing, how we'll know it worked.

## 2. Problem
> User's situation and cost, in their words, no solution mentioned. State the evidence and its strength; state what happens if nothing ships.
> Weak: "Users need a bulk export button." Strong: "Analysts pull data one record at a time for board reporting — ~2h for 40 records, three built spreadsheet workarounds. Named in 2 of 6 Q2 churn interviews."

| Evidence | Shows | Strength |
|---|---|---|
| | | |

## 3. Users and use cases
> Name the primary segment and their job. Name who's affected but NOT served (admins, support, the buyer who isn't the user). "All users" = segmentation not done yet.

**Primary:** · **Secondary:** · **Not served:**

## 4. Success metrics
> Each metric needs baseline → target → timeframe or it can't be graded later. Every primary metric gets a guardrail (what you refuse to break chasing it) — without one, the metric gets gamed.
> Weak: "Increase engagement." Strong: "Primary: time-to-report 2h→<15min in 60 days. Guardrail: export errors stay <1%."

| Metric | Type | Baseline | Target | By when | Instrumented? |
|---|---|---|---|---|---|
| | Primary/Secondary/Guardrail | | | | |

## 5. Solution overview
> User-visible experience, not architecture. A short flow beats a feature list. Link mocks, or say "design not started."

## 6. Requirements
> Numbered for reference in review/tickets. Behavior and rules, not implementation — "enforces a 10k-row cap and tells the user why," not "paginated Redis queue."
> Cover the hard cases explicitly: empty/first-run, failure, partial success, permissions, limits, concurrency. An explicit punt ("out of scope, blocked with a message") is a decision; silence is a future bug report.

| # | Requirement | Priority | Notes |
|---|---|---|---|
| R1 | | P0 | |

> P0 = ship-blocking, P1 = expected but cuttable, P2 = if free.

## 7. Non-goals
> The highest-leverage section. List what a reader might assume is in scope and say why it isn't (deferred / different problem / not worth it) — this ends arguments before they start.

- **[Thing]** — [why not now]

## 8. Timeline and delivery expectations
> **Hard deadline** = imposed from outside with a real consequence (signed customer commitment, regulation, event, partner launch). **Soft target** = internal, can move. Teams routinely defend a soft date like it's hard — say which one this is.
> State what drives the date, what missing it costs, and — the single most useful line here — what gives first when the estimate slips: scope (name the requirement #s that drop), date, or quality. That's a decision to make now, not at 6pm on the last Friday.
> Strong: "Hard, Sep 30 — Acme's $240k renewal is contractually tied to this. If eng runs past Sep 15, R4/R5 become a fast-follow; date and correctness bar don't move."
> Build durations come from engineering, not the PRD — mark unknowns `[NEEDS ESTIMATE]` rather than guessing.

**Deadline type:** Hard / Soft / None · **Driven by:** · **Cost of missing it:**

| Milestone | Date | Owner | Confidence | Depends on |
|---|---|---|---|---|
| Requirements locked | | | High/Med/Low | |
| Design complete | | | | |
| Eng start | `[NEEDS ESTIMATE]` | | | |
| Code freeze | | | | |
| Beta | | | | |
| GA | | | | |

> Delete the rows that don't mean anything for this piece of work — a two-day change doesn't need six milestones. Confidence beats false precision: "Low — blocked on the platform team's Q3 plan" tells a reader more than a confident wrong date.

**If the plan slips, what gives first:** scope / date / quality — [which, and why]

## 9. Dependencies and constraints
> Other teams, external services, contracts/regulation, platform limits — each with an owner and a need-by date. An unowned dependency is the most common reason §8 stops being true.

## 10. Risks and open questions
> No owner + no date = a decision made by accident. Assign both, even provisionally.

| Risk / question | Impact | Owner | Needed by |
|---|---|---|---|
| | | | |

## 11. Rollout
> How it reaches users (flag, % rollout, beta cohort, migration) and what triggers a rollback. What support/sales need to know before customers see it.

## 12. Appendix
> Research, competitive notes, alternatives considered and why rejected — keeping this stops the same alternative from being relitigated every month.
