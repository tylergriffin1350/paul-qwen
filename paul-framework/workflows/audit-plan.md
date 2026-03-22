<purpose>
Run enterprise-grade architectural audit on a plan.
</purpose>

<when_to_use>
- After /paul/plan
- Before /paul/apply
- Enterprise/commercial projects
</when_to_use>

<process>

<step name="verify_audit_enabled">
1. Check `.paul/config.md`
2. Verify `enterprise_plan_audit.enabled: true`
3. If not enabled: warn and exit (or continue if user insists)
</step>

<step name="load_plan">
1. Read PLAN.md to audit
2. Extract:
   - Acceptance criteria
   - Tasks
   - Files to modify
   - Boundaries
</step>

<step name="architectural_review">
Evaluate:
1. **Soundness:** Does approach make sense?
2. **Security:** Any vulnerabilities introduced?
3. **Scalability:** Will this scale?
4. **Edge cases:** What's missing?
5. **Compliance:** Any regulatory concerns?
</step>

<step name="auto_apply_findings">
For each finding:
- **Must-have:** Auto-apply to plan
- **Strongly recommended:** Auto-apply with note
- **Nice-to-have:** Log for future consideration
</step>

<step name="create_audit_report">
Create `.paul/phases/{phase}/{plan}-AUDIT.md`:

```markdown
# Audit: {plan-name}

**Audited:** {timestamp}

## Findings

### Must-Have

1. {Finding}
   **Applied:** Yes
   **Changes:** {What was modified}

### Strongly Recommended

1. {Finding}
   **Applied:** Yes
   **Changes:** {What was modified}

### Nice-to-Have

1. {Finding}
   **Applied:** No (deferred)
```
</step>

<step name="display_summary">
```
════════════════════════════════════════
AUDIT COMPLETE
════════════════════════════════════════

Findings:
- Must-have: {N} (all applied)
- Recommended: {M} (all applied)
- Nice-to-have: {K} (logged)

────────────────────────────────────────
Report: .paul/phases/{phase}/{plan}-AUDIT.md

▶ NEXT: Review changes, then /paul/apply
────────────────────────────────────────
```
</step>

</process>

<output>
- AUDIT.md created
- Plan updated with findings
- Ready for APPLY
</output>
