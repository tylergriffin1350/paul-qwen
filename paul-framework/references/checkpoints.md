# Checkpoints Reference

**Purpose:** Define checkpoint types and usage guidelines for PAUL plans.

---

## Checkpoint Types

| Type | Use For | Behavior |
|------|---------|----------|
| `checkpoint:decision` | Implementation choices requiring human input | Pauses, presents options, waits for selection |
| `checkpoint:human-verify` | Visual/functional verification | Pauses, presents verification steps, waits for approval |
| `checkpoint:human-action` | Truly unavoidable manual steps (rare) | Pauses, describes action, waits for confirmation |

---

## When to Use Checkpoints

### checkpoint:decision

Use when:
- Architecture decision needed
- Multiple valid approaches exist
- User preference matters
- Tradeoffs require human judgment

**Example:**
```xml
<task type="checkpoint:decision" gate="blocking">
  <decision>Database for user sessions</decision>
  <context>Need persistent session storage</context>
  <options>
    <option id="redis">
      <name>Redis</name>
      <pros>Fast, purpose-built for sessions</pros>
      <cons>Additional infrastructure</cons>
    </option>
    <option id="database">
      <name>PostgreSQL</name>
      <pros>Uses existing infrastructure</pros>
      <cons>Slower than Redis</cons>
    </option>
  </options>
  <resume-signal>Select: redis or database</resume-signal>
</task>
```

### checkpoint:human-verify

Use when:
- Visual verification required
- Functional testing needed
- User must confirm behavior
- AI cannot verify outcome

**Example:**
```xml
<task type="checkpoint:human-verify" gate="blocking">
  <what-built>Login form with validation</what-built>
  <how-to-verify>
    1. Run: npm run dev
    2. Visit: http://localhost:3000/login
    3. Test: Enter invalid email, submit
    4. Confirm: Error message appears
  </how-to-verify>
  <resume-signal>Type "approved" to continue, or describe issues</resume-signal>
</task>
```

### checkpoint:human-action

Use when:
- External system access required
- Manual deployment step
- Unavoidable human intervention

**Example:**
```xml
<task type="checkpoint:human-action" gate="blocking">
  <action>Deploy to staging environment</action>
  <instructions>
    1. Open Vercel dashboard
    2. Select project
    3. Click "Deploy"
    4. Wait for deployment complete
  </instructions>
  <verification>
    Confirm deployment URL is accessible
  </verification>
  <resume-signal>Type "done" when deployment complete</resume-signal>
</task>
```

---

## Checkpoint Placement Guidelines

### Do:
- Place checkpoints AFTER automated work completes
- Place BEFORE dependent decisions
- Use for genuine human-only steps
- Keep checkpoint count minimal (1-3 per plan)

### Don't:
- Use checkpoints for AI-verifiable work
- Create checkpoint fatigue (too frequent)
- Block on trivial decisions
- Use human-action unless truly unavoidable

---

## Gate Behavior

All checkpoints are **blocking** (`gate="blocking"`):
- Execution STOPS at checkpoint
- User MUST respond to continue
- No automatic progression

**Resume signals:**
- `checkpoint:decision` → "Select: option-a" or "Select: option-b"
- `checkpoint:human-verify` → "approved" or issue description
- `checkpoint:human-action` → "done"

---

## Recording Decisions

When `checkpoint:decision` resolved:
1. Record to STATE.md `### Decisions` section
2. Include: decision, rationale, impact
3. Continue with chosen direction

**Example STATE.md entry:**
```markdown
### Decisions

| Decision | Phase | Impact |
|----------|-------|--------|
| Use Redis for sessions | Phase 2 | Infrastructure added |
```

---

## Anti-Patterns

**Checkpoint fatigue:**
```xml
<!-- BAD: Too many checkpoints -->
<task type="checkpoint:human-verify">Verify file created</task>
<task type="checkpoint:human-verify">Verify function exists</task>
<task type="checkpoint:decision">Choose variable name</task>

<!-- GOOD: Checkpoints for meaningful decisions only -->
<task type="auto">Create file with function</task>
<task type="checkpoint:human-verify">Test full workflow</task>
```

**Avoidable human-action:**
```xml
<!-- BAD: AI could do this -->
<task type="checkpoint:human-action">Run npm install</task>

<!-- GOOD: AI runs commands -->
<task type="auto">Run npm install and verify</task>
```
