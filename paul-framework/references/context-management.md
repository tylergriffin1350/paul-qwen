# Context Management Reference

**Purpose:** Guidelines for managing context across PAUL sessions.

---

## Context Files Hierarchy

| File | Purpose | When to Read |
|------|---------|--------------|
| `.paul/PROJECT.md` | Business context, requirements | Every session start |
| `.paul/STATE.md` | Current position, session continuity | Every command |
| `.paul/ROADMAP.md` | Phase structure, progress | Planning, progress checks |
| `.paul/phases/*/SUMMARY.md` | What was built | Before dependent work |
| `.paul/HANDOFF-*.md` | Session handoff | During resume |

---

## Context Loading Strategy

### Minimal (Recommended)
Load only what's needed:
```
@.paul/STATE.md
@.paul/PROJECT.md
@path/to/current/work.ts
```

### Full (When Needed)
Load for major context shifts:
```
@.paul/PROJECT.md
@.paul/STATE.md
@.paul/ROADMAP.md
@.paul/phases/01-foundation/01-01-SUMMARY.md
@.paul/phases/01-foundation/01-02-SUMMARY.md
```

---

## Avoiding Context Rot

**Problem:** Context window fills with accumulated tokens, degrading attention.

**PAUL Solution:**
1. **Fresh context per task** - Each plan loads only what it needs
2. **State digest** - STATE.md is <100 lines, not full history
3. **Handoff lifecycle** - Old handoffs archived after consumption
4. **Summary references** - Reference SUMMARY.md, don't re-read all prior work

---

## Session Continuity

### Before Pause
1. Run `/paul/pause [reason]`
2. Creates HANDOFF-{context}.md
3. Updates STATE.md with resume instructions

### After Resume
1. Run `/paul/resume [handoff-path]`
2. Reads STATE.md + HANDOFF
3. Presents ONE next action

---

## Context Limits

### Warning Thresholds
| Context Usage | Action |
|---------------|--------|
| 50% | Normal operation |
| 70% | Consider `/paul/pause` |
| 80% | Strongly recommend pause |
| 90% | Critical - pause required |

### Recovery
When approaching limit:
1. Run `/paul/pause "context limit"`
2. Start new session
3. Run `/paul/resume`
4. Fresh context window, same state

---

## Anti-Patterns

**Reflexive chaining:**
```markdown
<!-- BAD: Plan 03 refs Plan 02, which refs Plan 01 -->
<context>
@.paul/phases/01-foundation/01-01-SUMMARY.md
@.paul/phases/01-foundation/01-02-SUMMARY.md
</context>

<!-- GOOD: Only reference what's genuinely needed -->
<context>
@.paul/phases/01-foundation/01-02-SUMMARY.md
<!-- Only this one - it exports the type we need -->
</context>
```

**Full history loading:**
```markdown
<!-- BAD: Loading everything -->
<context>
@.paul/PROJECT.md
@.paul/STATE.md
@.paul/ROADMAP.md
@.paul/phases/*/*-SUMMARY.md  <!-- All of them! -->
@.paul/phases/*/*-PLAN.md
</context>

<!-- GOOD: Selective loading -->
<context>
@.paul/STATE.md
@.paul/ROADMAP.md
@.paul/phases/02-api/02-01-SUMMARY.md
<!-- Only the prior plan we depend on -->
</context>
```
