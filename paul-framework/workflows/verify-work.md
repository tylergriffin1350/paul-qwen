<purpose>
Guide user through manual acceptance testing of built features.
</purpose>

<when_to_use>
- After APPLY phase complete
- Before UNIFY (optional)
- When user verification needed
</when_to_use>

<process>

<step name="identify_scope">
1. Check $ARGUMENTS for specific phase/plan
2. If no argument: use most recent SUMMARY.md
3. Read SUMMARY.md for testable deliverables
</step>

<step name="extract_testable_items">
1. Read acceptance criteria from PLAN.md
2. Read "What Was Built" from SUMMARY.md
3. Generate test checklist:
   - Each AC becomes a test
   - Each feature becomes a test
</step>

<step name="generate_checklist">
Create test checklist:

| Test | Expected | Status |
|------|----------|--------|
| AC-1: User login | Returns JWT token | ○ |
| AC-2: Invalid login | Returns 401 | ○ |
| Feature: Dashboard | Shows metrics | ○ |
</step>

<step name="guide_testing">
For each test:
1. Present test description
2. Present expected behavior
3. Ask user to perform test
4. Record result: PASS / FAIL / PARTIAL / SKIP
5. If FAIL: capture issue details
</step>

<step name="log_issues">
For each failed test:
1. Create/log to `.paul/phases/{phase}/{plan}-UAT.md`
2. Document:
   - Issue description
   - Steps to reproduce
   - Expected vs actual
   - Severity
</step>

<step name="present_verdict">
Display summary:
```
════════════════════════════════════════
VERIFICATION COMPLETE
════════════════════════════════════════

Tests: {N} passed, {M} failed, {K} skipped

Verdict: PASS / FAIL / PARTIAL

────────────────────────────────────────
Issues logged: .paul/phases/{phase}/{plan}-UAT.md

▶ NEXT:
  If PASS: /paul/unify to close loop
  If FAIL: /paul/plan-fix to address issues
────────────────────────────────────────
```
</step>

</process>

<output>
- Test results recorded
- Issues logged to UAT.md
- Clear verdict and next steps
</output>
