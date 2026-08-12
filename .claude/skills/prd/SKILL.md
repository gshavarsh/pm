---
name: prd
description: Write a product requirements document (PRD) — problem framing, users, success metrics, scope, non-goals, requirements, timeline, risks, open questions. Use this whenever the user asks for a PRD, product spec, feature spec, one-pager, requirements doc, or "write this up for engineering", and also when they describe a feature idea and want it turned into something a team could actually build from. Use it for editing or reviewing an existing PRD too, not just writing from scratch.
---

# Writing a PRD

A PRD's job: make the problem, the bet, and the boundaries legible enough that engineering, design, and leadership can commit or push back — before the team spends weeks finding out the hard way. Not completeness; legibility.

Read `references/prd-template.md` for the structure and per-section guidance.

## Before writing

Ask only where a wrong guess would send the team in the wrong direction, batched as one round:

- Who has this problem, and what's the evidence?
- What happens if we don't build it?
- What does success look like, in numbers?
- What's deliberately out of scope?
- Is there a real deadline, and what makes it real (vs. an internal hope)?

No answers is normal — draft anyway and mark the gaps `[ASSUMPTION]`. A draft with visible holes beats a delayed one; the holes are what the team argues about productively.

## Depth

Match length to the size of the bet. Two-day change: problem, users, success metric, scope, non-goals, timeline, open questions — one page. Quarter-long initiative: the full template. Length isn't evidence of thinking.

## Output

Save to `prds/YYYY-MM-DD-short-slug.md` unless told otherwise. Afterward, tell the user the biggest assumption you made and the open question most likely to change scope — not a recap of what they can already read.

When requirements are ready to become stories with testable criteria, hand off to the `acceptance-criteria` skill; it covers the edge cases a PRD intentionally leaves coarse.
