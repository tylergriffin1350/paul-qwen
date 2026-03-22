# Work Units Reference

**Purpose:** Define appropriate sizing for PAUL work units.

---

## Hierarchy

```
Milestone
└── Phase
    └── Plan
        └── Task
```

---

## Milestone

**Scope:** Major version or feature set

**Duration:** 2-8 weeks

**Phases:** 3-8 phases

**Example:**
```
Milestone: v1.0 MVP
- Phase 1: Foundation
- Phase 2: Authentication
- Phase 3: Core API
- Phase 4: UI
```

---

## Phase

**Scope:** Coherent feature area

**Duration:** 3-10 days

**Plans:** 2-5 plans

**Example:**
```
Phase 2: Authentication
- Plan 01: User model
- Plan 02: Login endpoint
- Plan 03: JWT middleware
- Plan 04: Password reset
```

---

## Plan

**Scope:** Single concern

**Duration:** 1-4 hours

**Tasks:** 2-5 tasks

**Example:**
```
Plan 02-02: Login endpoint
- Task 1: Create POST /api/auth/login
- Task 2: Validate credentials
- Task 3: Return JWT on success
- Checkpoint: Human verification
```

---

## Task

**Scope:** Atomic unit of work

**Duration:** 10-30 minutes

**Verification:** One command or check

**Example:**
```
Task 1: Create login endpoint
- Files: src/api/auth/login.ts
- Action: Implement POST handler
- Verify: curl returns 200 + JWT
- Done: AC-1 satisfied
```

---

## Sizing Guidelines

### Plan Sizing

**Too small:**
- 1 task
- <30 minutes
- Trivial change

**Just right:**
- 2-5 tasks
- 1-4 hours
- Single feature

**Too large:**
- >5 tasks
- >4 hours
- Multiple features

**Fix:** Split into multiple plans

---

### Phase Sizing

**Too small:**
- 1 plan
- <1 day
- Minor feature

**Just right:**
- 2-5 plans
- 3-10 days
- Coherent feature area

**Too large:**
- >5 plans
- >2 weeks
- Multiple feature areas

**Fix:** Split into multiple phases

---

## Vertical Slicing

**Prefer vertical slices:**
```
GOOD: Plan 01 = User (model + API + tests)
      Plan 02 = Product (model + API + tests)

BAD:  Plan 01 = All models
      Plan 02 = All APIs
      Plan 03 = All tests
```

**Why:**
- Each plan delivers working functionality
- Easier to verify
- Clearer acceptance criteria
- Can ship incrementally

---

## Dependency Management

### Parallel Candidates

Plans with no dependencies:
```yaml
depends_on: []
autonomous: true
```

Can run in same wave:
```
Wave 1: Plan 01-01, Plan 01-02, Plan 01-03
```

### Sequential (Genuine Dependency)

Plans that need prior output:
```yaml
depends_on: ["01-01"]
```

Must run after dependency:
```
Wave 1: Plan 01-01
Wave 2: Plan 01-02 (needs 01-01 types)
Wave 3: Plan 01-03 (needs 01-02 API)
```

### Avoid Reflexive Chaining

```yaml
# BAD: False dependency
depends_on: ["01-01"]  # Doesn't actually need output

# GOOD: Genuine dependency
depends_on: ["01-01"]  # Imports User type from 01-01
```

---

## Work Unit Quality Checklist

### Plan Quality
- [ ] 2-5 tasks
- [ ] Single concern
- [ ] Clear acceptance criteria
- [ ] Verification for each task
- [ ] Boundaries defined

### Phase Quality
- [ ] 2-5 plans
- [ ] Coherent feature area
- [ ] Clear deliverables
- [ ] Dependencies mapped

### Task Quality
- [ ] Files specified
- [ ] Action is specific
- [ ] Verification command
- [ ] Done criteria clear
- [ ] Links to acceptance criteria

---

## Anti-Patterns

**Epic plans:**
```
<!-- BAD: 15 tasks -->
Plan: "Implement entire authentication system"
Tasks: [15 items...]

<!-- GOOD: Focused plans -->
Plan 01: "User model with password hashing"
Plan 02: "Login endpoint with JWT"
Plan 03: "Auth middleware"
```

**Horizontal slicing:**
```
<!-- BAD: Layers across whole app -->
Phase 1: All database models
Phase 2: All API endpoints
Phase 3: All UI components

<!-- GOOD: Vertical features -->
Phase 1: User management (model + API + UI)
Phase 2: Authentication (model + API + UI)
```

**Mystery dependencies:**
```
<!-- BAD: Implicit chaining -->
Plan 01 → Plan 02 → Plan 03 (why?)

<!-- GOOD: Explicit dependencies -->
Plan 01: User model
Plan 02: Login (depends on 01-01 for User type)
Plan 03: Dashboard (depends on 01-02 for auth)
```
