# Decisions

One file per settled decision, numbered in order: `0001-short-title.md`. Write one when an open decision in `CLAUDE.md` is resolved, then move it out of that table.

Keep each one short:

```markdown
# 0001 Title

Status: accepted (YYYY-MM-DD)

## Context
What forced the decision, and the options considered.

## Decision
What we chose.

## Consequences
What gets easier, what gets harder, and what would make us revisit it.
```

If a later decision replaces one, mark the old one `Status: superseded by 000N` rather than deleting it.
