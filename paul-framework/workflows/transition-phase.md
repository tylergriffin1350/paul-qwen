<purpose>
Transition between phases: evolve PROJECT.md, update ROADMAP.md, create git commit, and prepare for next phase. This is MANDATORY after the last plan in a phase completes UNIFY.
</purpose>

<when_to_use>
- Last plan in phase has completed UNIFY
- Phase is now complete
- Ready to move to next phase
</when_to_use>

<loop_context>
Executed at end of UNIFY when phase is complete.
Prepares for next phase's first PLAN.
</loop_context>

<required_reading>
@.paul/STATE.md
@.paul/ROADMAP.md
@.paul/PROJECT.md
@.paul/phases/{completed-phase}/*-SUMMARY.md (all summaries from completed phase)
</required_reading>

<references>
@./.qwen/paul-framework/references/git-strategy.md
</references>

<process>

<step name="gather_phase_outputs">
1. Read all SUMMARY.md files from completed phase
2. Extract:
   - What was built (files, features)
   - Decisions made
   - Patterns established
   - Technical debt introduced
3. Synthesize into phase deliverable statement
</step>

<step name="evolve_project_md">
**Move requirements from "Active" to "Validated (Shipped)":**

1. Read `.paul/PROJECT.md`
2. For each requirement that was addressed in this phase:
   - Move from "Active (In Progress)" to "Validated (Shipped)"
   - Add ship date and version
3. Promote requirements from "Planned (Next)" to "Active (In Progress)" for next phase
4. Update "Current State" section with new version
5. Update "Last Updated" timestamp

**Example transformation:**
```markdown
### Before (Active)
- [ ] User authentication with JWT

### After (Validated)
- [x] User authentication with JWT — v0.1.0
```
</step>

<step name="update_roadmap_md">
**Mark phase as complete:**

1. Read `.paul/ROADMAP.md`
2. Update phase row in table:
   - Status: "In progress" → "Complete"
   - Completed: Add date
3. Update phase details section:
   - Add completion date
   - Add brief summary of what was delivered
4. If milestone is now complete:
   - Update milestone status to "Complete"
   - Prepare for `/paul/complete-milestone`
5. Update "Last updated" timestamp
</step>

<step name="create_git_commit">
**Create atomic commit for phase:**

1. Stage all `.paul/` changes:
   ```bash
   git add .paul/
   ```

2. Create commit with conventional commit message:
   ```bash
   git commit -m "feat(phase-{N}): {phase-name}

   - Deliverable 1
   - Deliverable 2
   - Deliverable 3

   PAUL: Phase {N} complete"
   ```

3. If configured to tag milestones and milestone is complete:
   ```bash
   git tag -a "v{version}" -m "Milestone {version} - {milestone-name}"
   ```

**Note:** If git is not initialized or user declines commit, log decision to STATE.md.
</step>

<step name="clean_handoffs">
**Archive or delete stale handoff files:**

1. Find all HANDOFF-*.md files:
   ```bash
   ls .paul/HANDOFF-*.md 2>/dev/null
   ```

2. For each handoff:
   - If related to completed phase: archive or delete
   - If still relevant (current phase): keep

3. Display:
   ```
   Cleaned up {N} stale handoff files.
   ```
</step>

<step name="route_to_next_phase">
**Determine and present next action:**

1. Read updated ROADMAP.md
2. Identify next incomplete phase
3. If next phase exists:
   ```
   ════════════════════════════════════════
   PHASE {N} COMPLETE — READY FOR PHASE {N+1}
   ════════════════════════════════════════

   Completed: {phase-name}
   [Brief summary of what was delivered]

   Next: Phase {N+1} — {next-phase-name}

   ────────────────────────────────────────
   ▶ NEXT: /paul/plan {N+1}
     Define the first plan for {next-phase-name}.
   ────────────────────────────────────────
   ```

4. If no more phases (milestone complete):
   ```
   ════════════════════════════════════════
   MILESTONE COMPLETE — READY FOR NEXT
   ════════════════════════════════════════

   Completed: {milestone-name}
   All {N} phases shipped.

   ────────────────────────────────────────
   ▶ NEXT: /paul/complete-milestone
     Archive milestone and prepare for next.
   ────────────────────────────────────────
   ```
</step>

</process>

<output>
- Updated PROJECT.md (requirements evolved)
- Updated ROADMAP.md (phase marked complete)
- Git commit created (if git enabled)
- Stale handoffs cleaned
- Clear routing to next phase or milestone completion
</output>

<error_handling>
**Git not initialized:**
- Skip git commit step
- Log to STATE.md: "Git not initialized - manual commit recommended"
- Continue with remaining steps

**No SUMMARY.md found:**
- Cannot transition without SUMMARY
- Error: "Phase transition requires at least one SUMMARY.md"
- Return to UNIFY to create SUMMARY

**ROADMAP.md missing:**
- Cannot update phase status
- Ask user to create ROADMAP.md or run init-project
</error_handling>

<anti_patterns>
**Skipping transition:**
NEVER go directly from UNIFY to next phase's PLAN without transition.
This skips:
- PROJECT.md evolution
- ROADMAP.md updates
- Git commits
- Handoff cleanup

**Partial updates:**
Update ALL of: PROJECT.md, ROADMAP.md, STATE.md. Don't leave any stale.

**Forgetting git commit:**
Each phase should have an atomic commit. This is the audit trail.
</anti_patterns>
