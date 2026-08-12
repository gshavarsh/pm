# pm

Product management skills for [Claude Code](https://claude.com/claude-code) — a PRD writer and an acceptance-criteria writer — plus the workspace conventions they follow.

The skills are plain markdown. There is nothing to install and no dependencies; Claude Code discovers them from the `.claude/skills/` directory automatically.

## Setup on a new machine

```bash
git clone https://github.com/gshavarsh/pm.git
cd pm
claude
```

That's it. Ask for "a PRD for <idea>" or "acceptance criteria for this story" and the matching skill loads. `CLAUDE.md` loads on its own and carries the conventions both skills rely on.

To confirm the skills registered, run `/skills` inside Claude Code — `prd` and `acceptance-criteria` should both be listed.

### Using it inside an existing project

Clone it as a subfolder instead:

```bash
git clone https://github.com/gshavarsh/pm.git PM
```

Skills in a nested `.claude/skills/` are directory-scoped: they apply to work under that folder and stay out of the way everywhere else in the parent project. Both skills write their output with paths relative to this folder, so both layouts work unchanged.

## What's here

| Path | Purpose |
|---|---|
| `.claude/skills/prd/SKILL.md` | When and how to write a PRD — what to ask first, how deep to go |
| `.claude/skills/prd/references/prd-template.md` | The 12-section template, loaded only when a PRD is actually being written |
| `.claude/skills/acceptance-criteria/SKILL.md` | Testable AC as flat bullets, with the coverage list that catches edge cases |
| `CLAUDE.md` | Conventions shared by both skills — naming, traceability, never fabricating evidence |
| `prds/`, `stories/` | Where output lands |

## Design notes

**Guidance lives in exactly one layer.** `CLAUDE.md` always loads, so rules that apply to all PM work live there and the skills don't repeat them. Section-by-section PRD guidance lives only in the template, not in the skill body. When editing, keep it that way — duplicated guidance drifts out of sync and costs context on every invocation.

**Acceptance criteria are bullets, not Gherkin.** Given/When/Then costs three lines to say what one sentence says. Each bullet still carries the same information — who, action, observable result. The skill honors an explicit Given/When/Then request (a BDD suite consuming the ticket, say) as an exception.

**Nothing assumes a domain.** No business model, buyer/user split, or platform is baked in. Product context that matters gets stated as an assumption in the document rather than guessed silently.

## Adding a skill

Create `.claude/skills/<name>/SKILL.md` with `name` and `description` frontmatter. The description decides whether the skill ever triggers — write it as what it does plus when to reach for it, using phrasings someone would actually type. Keep the body focused on judgment; push templates and long checklists into a `references/` subfolder so they load only when needed.
