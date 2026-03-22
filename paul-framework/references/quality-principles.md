# Quality Principles Reference

**Purpose:** Define quality standards for PAUL work.

---

## Plan Quality

### Specificity
- Tasks have clear files + action + verify + done
- Acceptance criteria are testable
- Boundaries protect completed work

### Scope
- 2-3 tasks per plan maximum
- Single concern per plan
- ~50% context usage target

### Dependencies
- Genuine dependencies only (not reflexive chaining)
- Wave execution for parallel candidates
- Clear dependency graph

---

## Execution Quality

### Verification
- Every task has verification step
- No "looks right" assumptions
- Commands prove correctness

### Checkpoint Handling
- Checkpoints block until resolved
- Decisions recorded to STATE.md
- User approvals captured

### Boundary Respect
- DO NOT CHANGE sections honored
- Scope limits observed
- Protected files untouched

---

## Summary Quality

### Completeness
- All acceptance criteria results documented
- Deviations explained
- Decisions captured

### Specificity
- One-liner is substantive (not "Phase complete")
- Files table with purpose
- Metrics recorded

### Continuity
- Next phase readiness noted
- Concerns and blockers documented
- Patterns established recorded

---

## State Quality

### Accuracy
- Loop position reflects reality
- Progress percentages correct
- Timestamps current

### Digestibility
- Under 100 lines target
- Recent decisions only (3-5)
- Active blockers only

### Continuity
- Next action clear
- Resume context sufficient
- Session handoff complete

---

## Code Quality

### Atomic Commits
- One commit per task (ideal)
- One commit per plan (minimum)
- Conventional commit format

### Testing
- Automated tests for logic
- Manual verification for UX
- Edge cases covered

### Documentation
- Code comments for why (not what)
- README updated if needed
- API docs current

---

## Quality Gates

### Before APPLY
- [ ] Plan approved by user
- [ ] Required skills loaded
- [ ] Acceptance criteria testable
- [ ] Boundaries clear

### Before UNIFY
- [ ] All tasks executed
- [ ] All verifications passed
- [ ] All checkpoints resolved
- [ ] Deviations documented

### Before Phase Complete
- [ ] All plans have SUMMARY.md
- [ ] All AC results recorded
- [ ] Git commit created
- [ ] ROADMAP.md updated
- [ ] PROJECT.md evolved

---

## Anti-Patterns

**Vague planning:**
```
<!-- BAD -->
<task>
  <name>Set up auth</name>
  <action>Add authentication</action>
</task>

<!-- GOOD -->
<task>
  <name>Create JWT login endpoint</name>
  <action>POST /api/auth/login with bcrypt validation</action>
</task>
```

**Skipping verification:**
```
<!-- BAD: No verify step -->
<task type="auto">
  <name>Create user model</name>
  <action>Define User schema</action>
  <!-- No verify! -->
</task>

<!-- GOOD -->
<task type="auto">
  <name>Create user model</name>
  <action>Define User schema</action>
  <verify>npx prisma validate passes</verify>
</task>
```

**Incomplete summaries:**
```
<!-- BAD -->
# Phase 2 Summary
Phase complete.

<!-- GOOD -->
# Phase 2 Summary
JWT authentication with refresh rotation.

## Acceptance Criteria Results
| AC-1: Login returns JWT | Pass |
| AC-2: Refresh rotates | Pass |
```
