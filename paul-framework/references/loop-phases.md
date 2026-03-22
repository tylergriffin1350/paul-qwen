# Loop Phases Reference

**Purpose:** Define the PAUL loop structure and transitions.

---

## The Loop

```
┌─────────────────────────────────────┐
│  PLAN ──▶ APPLY ──▶ UNIFY          │
│                                     │
│  Define    Execute    Reconcile     │
│  work      tasks      & close       │
└─────────────────────────────────────┘
```

**Never skip UNIFY.** Every plan needs a summary.

---

## Phase States

### PLAN Phase

**Entry:** From UNIFY (prior loop complete) or init (first plan)

**Activities:**
- Create PLAN.md
- Define acceptance criteria
- Specify tasks with verification
- Set boundaries

**Exit:** Plan approved → APPLY

**STATE.md marker:**
```
PLAN ──▶ APPLY ──▶ UNIFY
  ✓        ○        ○     [Plan created, awaiting approval]
```

---

### APPLY Phase

**Entry:** From PLAN (approval received)

**Activities:**
- Execute tasks sequentially
- Handle checkpoints
- Run verification
- Track progress

**Exit:** All tasks complete → UNIFY

**STATE.md marker:**
```
PLAN ──▶ APPLY ──▶ UNIFY
  ✓        ✓        ○     [Applying - tasks in progress]
```

---

### UNIFY Phase

**Entry:** From APPLY (execution complete)

**Activities:**
- Compare plan vs actual
- Create SUMMARY.md
- Update STATE.md
- Record decisions

**Exit:** Loop complete → Next PLAN or transition

**STATE.md marker:**
```
PLAN ──▶ APPLY ──▶ UNIFY
  ✓        ✓        ✓     [Loop complete - ready for next PLAN]
```

---

## Phase Transitions

### PLAN → APPLY
- **Trigger:** User approval
- **Validation:** Plan exists, not executed
- **Blocking:** Required skills must be loaded

### APPLY → UNIFY
- **Trigger:** All tasks complete
- **Validation:** All verifications passed
- **Blocking:** None (automatic progression)

### UNIFY → Next PLAN
- **Trigger:** Loop closed
- **Validation:** SUMMARY.md created
- **Blocking:** Transition workflow must run (if last plan in phase)

---

## Multi-Plan Phases

A phase can have multiple plans:

```
Phase 2: Authentication
├── Plan 01: User model
│   ├── PLAN.md
│   └── SUMMARY.md
├── Plan 02: Login endpoint
│   ├── PLAN.md
│   └── SUMMARY.md
└── Plan 03: JWT middleware
    ├── PLAN.md
    └── SUMMARY.md
```

**Loop completion:**
- Each plan completes its own loop
- Phase completes when all plans done
- Transition runs after last plan's UNIFY

---

## Loop Integrity Rules

1. **Never skip UNIFY** - Every plan must have SUMMARY.md
2. **Never run APPLY without approval** - Explicit user signal required
3. **Never proceed past incomplete loop** - Close current loop first
4. **Always run transition** - When last plan in phase completes

---

## State Tracking

### Current Position
```markdown
## Current Position

Milestone: v0.1 MVP
Phase: 2 of 4 (Authentication)
Plan: 02-03
Status: Applying
```

### Loop Position
```markdown
## Loop Position

Current loop state:
```
PLAN ──▶ APPLY ──▶ UNIFY
  ✓        ◉        ○     [Applying - Task 2 of 5]
```
```

---

## Anti-Patterns

**Skipping UNIFY:**
```
<!-- BAD: Plan without summary -->
.paul/phases/02-auth/
├── 02-01-PLAN.md
└── 02-02-PLAN.md    <!-- No SUMMARY.md! -->

<!-- GOOD: Every plan has summary -->
.paul/phases/02-auth/
├── 02-01-PLAN.md
├── 02-01-SUMMARY.md
├── 02-02-PLAN.md
└── 02-02-SUMMARY.md
```

**Mid-loop abandonment:**
```
<!-- BAD: Starting new plan without closing loop -->
PLAN 1: ○ → ✓ → ○   (UNIFY not run)
PLAN 2: ○ → ○ → ○   (Started anyway)

<!-- GOOD: Close loop first -->
PLAN 1: ○ → ✓ → ✓   (UNIFY complete)
PLAN 2: ○ → ○ → ○   (Now start new plan)
```
