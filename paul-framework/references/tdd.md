# TDD Reference

**Purpose:** Test-Driven Development workflow in PAUL.

---

## TDD Plan Structure

TDD plans have separate test and implementation phases:

```
Phase 2: Authentication
├── Plan 01: User model (TDD)
│   ├── 01-01: Write failing tests
│   ├── 01-02: Implement model to pass tests
│   └── 01-03: Refactor with tests green
├── Plan 02: Login endpoint (TDD)
│   ├── 02-01: Write failing tests
│   ├── 02-02: Implement endpoint
│   └── 02-03: Refactor
```

---

## TDD Plan Format

### Test-First Plan

```yaml
---
phase: 02-authentication
plan: 01
type: tdd
---

<objective>
## Goal
Write failing tests for User model

## Output
- User model tests (failing)
- Test infrastructure configured
</objective>

<tasks>

<task type="auto">
  <name>Set up test framework</name>
  <files>jest.config.js, package.json</files>
  <action>
    Configure Jest for TypeScript:
    - Install jest, ts-jest, @types/jest
    - Create jest.config.js
    - Add test script to package.json
  </action>
  <verify>npm test -- --listTests shows test files</verify>
  <done>Test framework configured</done>
</task>

<task type="auto">
  <name>Write User model tests</name>
  <files>src/models/User.test.ts</files>
  <action>
    Write tests for:
    - User creation with valid data
    - Password hashing on save
    - Email uniqueness validation
    - Password strength validation
  </action>
  <verify>npm test fails (expected - no implementation)</verify>
  <done>Tests written, failing as expected</done>
</task>

</tasks>
```

### Implementation Plan

```yaml
---
phase: 02-authentication
plan: 02
type: tdd
---

<objective>
## Goal
Implement User model to pass tests

## Output
- User model implementation
- All tests passing
</objective>

<tasks>

<task type="auto">
  <name>Implement User model</name>
  <files>src/models/User.ts</files>
  <action>
    Implement User model:
    - Define schema with Prisma
    - Add password hashing middleware
    - Add email validation
    - Add password strength check
  </action>
  <verify>npm test passes (all tests green)</verify>
  <done>All User tests passing</done>
</task>

</tasks>
```

---

## TDD Workflow

### Red Phase (Write Failing Test)
1. Write test for desired behavior
2. Run tests - should fail (RED)
3. Verify test fails for right reason

### Green Phase (Make It Pass)
1. Implement minimum code to pass
2. Run tests - should pass (GREEN)
3. Verify all tests pass

### Refactor Phase
1. Clean up implementation
2. Run tests - should still pass
3. Verify behavior unchanged

---

## TDD Acceptance Criteria

```gherkin
Given [test setup]
When [test action]
Then [expected assertion]
```

**Example:**
```gherkin
Given a new User with valid email and password
When the user is saved to database
Then the password is hashed (not plaintext)
And the email is lowercase and trimmed
```

---

## TDD Task Verification

### Test Creation Verification
```
<verify>
npm test -- User.test.ts

Expected: Tests fail (RED)
- Test file exists
- Tests are syntactically correct
- Tests fail because no implementation
</verify>
```

### Implementation Verification
```
<verify>
npm test -- User.test.ts

Expected: All tests pass (GREEN)
- 100% of User tests passing
- No skipped tests
- No false positives
</verify>
```

---

## TDD Boundaries

### What to Test
- Business logic
- Validation rules
- Edge cases
- Error handling

### What NOT to Test
- Third-party code
- Getters/setters without logic
- Implementation details

---

## TDD + PAUL Integration

### Separate Plans for TDD

For complex features, use separate TDD plans:
```
Plan 01: Tests for User model
Plan 02: Implementation for User model
Plan 03: Tests for auth endpoint
Plan 04: Implementation for auth endpoint
```

### Combined TDD Plan

For simple features, combine in one plan:
```
Plan 01: User model (TDD)
├── Task 1: Write tests (RED)
├── Task 2: Implement (GREEN)
└── Task 3: Refactor
```

---

## Anti-Patterns

**Testing implementation details:**
```typescript
// BAD: Testing internal state
test('sets this._password to hashed value', () => {
  expect(user._password).toMatch(/^\$2b\$/);
});

// GOOD: Testing behavior
test('password is hashed on save', async () => {
  const user = await User.create({ email, password });
  const isValid = await bcrypt.compare(password, user.passwordHash);
  expect(isValid).toBe(true);
});
```

**Green before red:**
```
<!-- BAD: Write implementation before tests -->
1. Implement User model
2. Write tests
3. Tests pass (but not TDD)

<!-- GOOD: Tests first -->
1. Write failing tests
2. Implement to pass
3. Tests pass (TDD)
```

**Skipping refactor:**
```
<!-- BAD: Green and done -->
Tests pass → Move on

<!-- GOOD: Red-Green-Refactor -->
Tests pass → Refactor → Tests still pass → Move on
```
