# UAT-ISSUES.md Template

Template for `.paul/phases/{phase}/{plan}-UAT.md` — user acceptance testing issues.

**Purpose:** Track issues found during manual verification.

---

## File Template

```markdown
# UAT Issues: Phase [N] Plan [NN]

**Tested:** [YYYY-MM-DD]
**Tester:** [Who tested]
**Verdict:** PASS / FAIL / PARTIAL

## Test Results

| Test | Expected | Actual | Status |
|------|----------|--------|--------|
| [Test 1] | [Expected behavior] | [What happened] | PASS / FAIL |
| [Test 2] | [Expected behavior] | [What happened] | PASS / FAIL |

## Issues Found

### Issue 1: [Title]

**Severity:** Critical / High / Medium / Low

**Steps to Reproduce:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected:**
[What should happen]

**Actual:**
[What actually happens]

**Evidence:**
[Screenshots, logs, etc.]

**Suggested Fix:**
[How to resolve]

---

### Issue 2: [Title]

[Same structure as above]

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | [N] |
| High | [N] |
| Medium | [N] |
| Low | [N] |

**Overall:** [Assessment]

**Recommendation:** [Ship as-is / Fix critical issues / Full retest]

---
*Tested via /paul/verify*
```

---

## When Created

During `/paul/verify` — manual acceptance testing.

## Lifecycle

1. `/paul/verify` → issues logged to UAT.md
2. `/paul/plan-fix` → fix plan created from issues
3. Issues fixed → re-verify
4. All pass → ship
