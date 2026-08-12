# PM workspace

Product management artifacts and the skills that produce them. The skills in `.claude/skills/` load automatically for work in this directory tree — clone this repo standalone, or drop it inside a larger project as a subfolder, and either way they stay scoped here rather than leaking into unrelated work.

## Layout

```
.
├── CLAUDE.md                              # this file — conventions for PM work
├── prds/                                  # PRDs, one file per feature
├── stories/                               # user stories with acceptance criteria
└── .claude/skills/
    ├── prd/SKILL.md                       # writing and reviewing PRDs
    │   └── references/prd-template.md     # the section-by-section template
    └── acceptance-criteria/SKILL.md       # testable AC for stories
```

The rules below apply to all PM work and load with this file, so the skills don't repeat them — keep it that way when editing either layer.

## Conventions

**Filenames** — `YYYY-MM-DD-short-slug.md`, dated when the document was started, not last edited. Stories that belong to a PRD reuse its slug with a suffix: `2026-08-11-bulk-export-story-3.md`.

**Link the chain.** A story links back to its PRD and names the requirement it implements (R1, R2…). Without that, nobody can answer "did we build what we specified?" six weeks later.

**Never fabricate evidence.** No invented percentages, user counts, benchmark figures, or competitor claims. If a number is needed and unknown, write `[ASSUMPTION]` with the reasoning, or list it as an open question with an owner. A single made-up figure that survives into a review costs more credibility than every good paragraph around it earns.

**Prefer a marked-up draft over a stalled one.** Missing information gets `[ASSUMPTION]` inline or an entry under Open questions — not a pause waiting for answers. Ask only when a wrong guess would send work in a genuinely different direction, and batch those questions instead of trickling them out.

**Write for a skimming reader.** Short paragraphs, tables for anything comparable, bold reserved for things that change a decision. Length is not evidence of thinking.

## Domain assumptions

Deliberately generic — no assumed business model, buyer/user split, or platform. When product context matters for a document (pricing model, compliance regime, sales motion), state the assumption in the document rather than stalling on it, and ask only when a wrong guess would change the work. Either way the answer lands in the doc, so the next reader inherits it.

## Adding skills here

New PM skills go in `.claude/skills/<name>/SKILL.md` with `name` and `description` frontmatter. The description is what decides whether the skill ever gets used — write it as "what it does + when to reach for it", including the phrasings someone would actually type. Keep SKILL.md focused on judgment and process; push templates, examples, and long checklists into `references/` so they load only when needed.
