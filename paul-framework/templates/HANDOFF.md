# HANDOFF.md Template

Template for `.paul/HANDOFF-{context}.md` — session handoff document.

**Purpose:** Capture complete context for session resumption.

---

## File Template

```markdown
# Handoff: [Context]

**Created:** [YYYY-MM-DD HH:MM]
**Session:** [Session identifier]

## Current Position

**Milestone:** [Name]
**Phase:** [N] of [Y]
**Plan:** [NN-PP]
**Loop:** PLAN ✓ → APPLY ○ → UNIFY ○

## What Was Completed

- [Task 1 completed]
- [Task 2 completed]

## In Progress

[What was being worked on when session ended]

## Next Actions

1. [Next immediate action]
2. [Following action]

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| [What was decided] | [Why] |

## Blockers

| Blocker | Resolution Path |
|---------|-----------------|
| [What's blocked] | [How to resolve] |

## Files Modified

- `path/to/file.ts` — [What changed]
- `path/to/another.ts` — [What changed]

## Context to Restore

[Key information needed to continue effectively]

---
*Resume with: /paul/resume .paul/HANDOFF-{context}.md*
```

---

## When Created

- During `/paul/pause [reason]`
- During `/paul/handoff [context]`
- Automatically at session end (if configured)

## Lifecycle

1. Created during pause
2. Read during `/paul/resume`
3. Archived after work proceeds
