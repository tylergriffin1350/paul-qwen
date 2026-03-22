# CONTEXT.md Template

Template for `.paul/phases/{phase-number}-{name}/{phase}-CONTEXT.md` — phase vision documentation.

**Purpose:** Capture implementation vision and decisions before planning.

---

## File Template

```markdown
# Phase [N]: [Name] — Context

## Vision

[What this phase achieves in plain language]

## Approach

[How we'll accomplish the vision]

## Key Decisions

| Decision | Rationale |
|----------|-----------|
| [What was decided] | [Why] |

## Constraints

- [Constraint 1]
- [Constraint 2]

## Risks

| Risk | Mitigation |
|------|------------|
| [What could go wrong] | [How we'll handle it] |

## Dependencies

- Depends on: Phase [N] ([what we need from it])
- Required by: Phase [N+1] ([what they need from us])

---
*Created during /paul/discuss [N]*
```

---

## When Created

During `/paul/discuss [phase]` — before `/paul/plan`.

## When Referenced

- During planning (ensures plan aligns with vision)
- During UNIFY (verifies vision achieved)
