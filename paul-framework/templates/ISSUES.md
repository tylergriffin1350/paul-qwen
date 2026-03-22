# ISSUES.md Template

Template for `.paul/ISSUES.md` or `.paul/phases/{phase}/ISSUES.md` — deferred issues log.

**Purpose:** Track issues discovered but not yet addressed.

---

## File Template

```markdown
# Deferred Issues

**Phase:** [N]
**Last Updated:** [YYYY-MM-DD]

## Open Issues

| ID | Issue | Origin | Effort | Revisit |
|----|-------|--------|--------|---------|
| 001 | [Brief description] | Phase [N], Plan [NN] | S/M/L | [When] |
| 002 | [Brief description] | Phase [N], Plan [NN] | S/M/L | [When] |

## Issue Details

### Issue 001: [Title]

**Description:**
[Full description]

**Origin:**
Discovered in Phase [N], Plan [NN]

**Impact:**
[What this affects]

**Effort Estimate:**
S / M / L

**Suggested Resolution:**
[How to fix when ready]

**Revisit Trigger:**
[When to address — e.g., "Before Phase 5", "After MVP"]

---

## Closed Issues

| ID | Issue | Resolution | Closed |
|----|-------|------------|--------|
| 000 | [Description] | [How resolved] | [Date] |

---
*Issues logged via /paul/consider-issues*
```

---

## When Created

- During UNIFY phase (issues discovered during execution)
- During /paul/consider-issues (triage output)

## Lifecycle

1. Issue discovered → logged to ISSUES.md
2. /paul/consider-issues → triaged (fix now / defer / close)
3. Fixed → moved to Closed Issues
