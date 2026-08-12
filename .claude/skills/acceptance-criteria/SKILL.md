---
name: acceptance-criteria
description: Write acceptance criteria for user stories — the testable conditions that decide whether a story is done. Use this whenever the user asks for acceptance criteria, AC, "definition of done" for a story, Given/When/Then or Gherkin scenarios, or wants a ticket/Jira story made ready for a sprint. Also use it when breaking a PRD or a feature into stories, when reviewing someone else's AC for gaps, or when a story is vague enough that engineering and QA would interpret it differently.
---

# Writing acceptance criteria

AC answer one question: how will we know, without arguing, that this story is done? Most bad AC fail one of three ways: **untestable** ("should be fast"), **happy-path only** (edge cases become bug tickets later), or **implementation in disguise** ("adds a `status` column" — tests the database, not the product, and locks in a design choice that wasn't ours to make).

A good criterion: a tester can pass/fail it without asking anyone; it describes observable behavior, not implementation; it covers exactly one thing (an "and" in the middle usually hides two); it's true independent of the others.

## 1. Check the story first

Every criterion inherits the vagueness of the story above it, so fix the story before writing any: is the **user** named (not "the user")? Is there a **why**, so the cases you forgot get judged sensibly? Is it **independently shippable**?

## 2. Work the coverage list

Happy path is the easy 20%. Decide explicitly whether each of these applies — "not applicable here" is a fine answer; skipping one silently is how the gap reaches production.

- **Paths** — happy path; alternates (keyboard, API, mobile); empty and first-run states
- **Limits and input** — boundaries (zero / one / max / over-limit); invalid input: what's rejected, the message, whether the user's work survives
- **Failures and permissions** — timeout, dependency down, partial success; who can't, and whether that reads as hidden / disabled / errored
- **State and data** — double-submit, stale tab, concurrent editors; audit trail, reversibility
- **Non-functional and scope** — perf, accessibility, analytics; plus what this story explicitly does *not* do

Two get skipped most: **error messages are AC** — "shows an error" is untestable, so specify the message or what it must tell the user. **Non-functional needs numbers** — "loads quickly" → "<2s p95 at 10k rows"; no agreed number yet → open question, not a criterion.

## 3. Write as flat bullets, not Gherkin

One criterion per bullet, short stable ID, no Given/When/Then scaffolding — it costs three lines to say what one sentence says.

> **[who/condition] + [action] → [observable result]**

```markdown
- **AC1** — A Viewer opening a report they don't own sees it read-only, with no Edit button.
- **AC2** — Exporting while the export service is down shows "Export failed. Your report is unchanged — try again in a moment.", re-enables Export, downloads nothing.
```

The condition ("who") is what gets dropped most — without it, someone tests as Admin and marks a Viewer-only rule failed. Group under bold subheads once a story passes ~5 criteria; keep IDs unique and sequential across groups, don't restart per group.

Exception: match the user's tracker convention if it differs, and use real Given/When/Then when they explicitly need it (e.g. a BDD suite consumes the ticket) — same coverage, different wrapper.

## Splitting

More than ~7-9 criteria usually means two stories. Split by role, flow step, CRUD verb, or core-vs-edge — and offer it rather than splitting silently, since the bundling may be deliberate.

## Output

```markdown
## [Story title]
**As a** [user] **I want** [capability] **so that** [outcome].
Implements: [PRD link] — R[n]

### Acceptance criteria
**Core flow**
- **AC1** — [condition + action → result]

**Errors and edge cases**
- **AC2** — [condition + action → result]

**Non-functional**
- **AC3** — [measurable expectation]

### Out of scope
- [thing excluded]

### Open questions
- [question] — needs [who] by [when]
```

Drop the subheads on short stories. Save to `stories/`; link back to the PRD and the requirement number it implements — that's what lets anyone later answer "did we build what we specified?"

Missing info is not a reason to stall: write the criteria, mark guesses `[ASSUMPTION]`, and ask only where any guess is equally likely to be wrong (an undocumented business rule, an unseen permission model).

## Reviewing existing AC

Run the coverage list against what's there; report gaps only, don't rewrite what's already fine. Order: production-risk gaps (permissions, data loss, failure handling) → "done?"-argument risks (untestable wording, missing messages) → style.
