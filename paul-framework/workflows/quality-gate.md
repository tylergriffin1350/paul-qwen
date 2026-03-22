<purpose>
Quality gate check before phase completion.
</purpose>

<when_to_use>
- Before marking phase complete
- Ensuring quality standards met
- Final verification
</when_to_use>

<process>

<step name="load_phase_artifacts">
1. Read all SUMMARY.md files from phase
2. Read PLAN.md files
3. Read any AUDIT.md, UAT.md files
</step>

<step name="check_quality_criteria">
Evaluate:
1. All acceptance criteria met?
2. All tests passing?
3. Code review completed?
4. Documentation updated?
5. No critical issues open?
</step>

<step name="generate_report">
Create quality report:

```markdown
# Quality Gate: Phase {N}

## Criteria

| Criteria | Status |
|----------|--------|
| AC met | ✓ |
| Tests passing | ✓ |
| Code reviewed | ○ |
| Documentation | ✓ |
| No critical issues | ✓ |

## Blockers
{Any blocking issues}

## Recommendation
{Pass / Fail / Conditional}
```
</step>

<step name="display_verdict">
```
════════════════════════════════════════
QUALITY GATE
════════════════════════════════════════

Phase {N}: {name}

Criteria: {N}/{M} passed

Verdict: PASS / FAIL / CONDITIONAL

{If CONDITIONAL: list conditions}
{If FAIL: list blockers}
```
</step>

</process>

<output>
- Quality report created
- Verdict delivered
- Clear next steps
</output>
