# DEBUG.md Template

Template for `.paul/phases/{phase-number}-{name}/{phase}-{plan}-DEBUG.md` — debugging session log.

**Purpose:** Track systematic debugging with persistent state.

---

## File Template

```markdown
# Debug: [Issue Description]

**Phase:** [N]
**Plan:** [NN-PP]
**Started:** [YYYY-MM-DD HH:MM]

## Symptom

[What's broken]

## Investigation

### Hypothesis 1: [Description]
- **Test:** [What we tried]
- **Result:** [What happened]
- **Verdict:** Confirmed / Ruled out

### Hypothesis 2: [Description]
- **Test:** [What we tried]
- **Result:** [What happened]
- **Verdict:** Confirmed / Ruled out

## Root Cause

[What was actually wrong]

## Fix

[What we did to fix it]

## Verification

[How we confirmed it's fixed]

## Prevention

[How we'll avoid this in the future]

---
*Debug session logged*
```

---

## When Created

During `/paul/debug` or ad-hoc debugging sessions.

## Key Principle

Debug with persistence — next session can pick up where you left off.
