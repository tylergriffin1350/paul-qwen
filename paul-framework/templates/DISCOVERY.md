# DISCOVERY.md Template

Template for `.paul/DISCOVERY.md` or `.paul/phases/{phase}/DISCOVERY.md` — codebase exploration results.

**Purpose:** Document patterns found during codebase exploration.

---

## File Template

```markdown
# Discovery: [Topic]

**Explored:** [YYYY-MM-DD]
**Scope:** [What areas of codebase]

## Patterns Found

### Pattern 1: [Name]
**Location:** `path/to/files/`
**Description:** [What it does]
**Usage:** [How it's used]

### Pattern 2: [Name]
**Location:** `path/to/files/`
**Description:** [What it does]

## Key Files

| File | Purpose |
|------|---------|
| `path/to/file.ts` | [What it does] |
| `path/to/another.ts` | [What it does] |

## Architecture Notes

[Observations about architecture]

## Recommendations

[What we should do based on findings]

---
*Discovered via /paul/discover*
```

---

## When Created

During `/paul/discover <topic>` — before planning.

## When Referenced

- During planning (informs approach)
- During research (provides codebase context)
