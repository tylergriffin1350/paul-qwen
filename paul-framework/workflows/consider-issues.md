<purpose>
Review deferred issues and triage.
</purpose>

<when_to_use>
- Ready to address deferred issues
- Before planning next phase
- Cleaning up technical debt
</when_to_use>

<process>

<step name="load_issues">
1. Read `.paul/STATE.md` for deferred issues
2. Or read $ARGUMENTS source file
3. Parse issue list
</step>

<step name="analyze_with_context">
For each issue:
1. Read current codebase context
2. Assess relevance
3. Estimate effort
</step>

<step name="triage">
For each issue, recommend:
1. **Fix now:** Create plan to address
2. **Defer:** Keep for later (update revisit trigger)
3. **Close:** No longer relevant
</step>

<step name="update_state">
Update STATE.md with triage decisions:
- Move fixed issues to "being addressed"
- Update deferred issues with new revisit triggers
- Remove closed issues
</step>

<step name="display_summary">
```
════════════════════════════════════════
ISSUES TRIAGED
════════════════════════════════════════

Reviewed: {N} issues

- Fix now: {M}
- Defer: {K}
- Close: {L}

────────────────────────────────────────
▶ NEXT: /paul/plan (to create fix plans)
────────────────────────────────────────
```
</step>

</process>

<output>
- Issues triaged
- STATE.md updated
- Ready for fix planning
</output>
