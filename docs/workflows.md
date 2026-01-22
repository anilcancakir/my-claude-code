# Workflow Documentation

Detailed workflows for common development scenarios.

## New Project Setup

### Complete Workflow

```
1. Create project directory
2. Initialize framework (Laravel/Flutter)
3. /project-guide  → Creates PROJECT.md
4. /brand-guide    → Creates BRAND.md (if UI project)
5. /claude-init    → Creates CLAUDE.md + hooks
6. Start development
```

### Laravel API Project

```bash
# 1. Create Laravel project
composer create-project laravel/laravel my-api

# 2. Enter project
cd my-api

# 3. Start Claude
claude

# 4. Initialize project
/project-guide
# Answer questions about your API

# 5. Initialize Claude config
/claude-init
# Select: Laravel API template
# Answer questions about conventions

# 6. Start developing
/plan user authentication system
```

### Laravel Fullstack Project

```bash
# 1. Create Laravel project
composer create-project laravel/laravel my-app

# 2. Add frontend dependencies
npm install

# 3. Start Claude
cd my-app
claude

# 4. Full initialization
/project-guide
/brand-guide
/claude-init
```

### Flutter App Project

```bash
# 1. Create Flutter project
flutter create my_app

# 2. Start Claude
cd my_app
claude

# 3. Initialize
/project-guide
/brand-guide
/claude-init
# Select: Flutter App template
```

---

## Feature Development Workflow

### Standard Flow (TDD)

```
1. /plan [feature]           → Get implementation plan
2. Review and approve plan
3. /tdd [feature]            → Start TDD workflow
4. Claude writes tests       → RED phase
5. Claude implements         → GREEN phase
6. Claude refactors          → REFACTOR phase
7. Review changes
8. Approve commit
```

### Example: Adding Order Management

```
User: /plan order management module

Claude: [Creates detailed plan with phases]
- Phase 1: Database migrations
- Phase 2: Order model and relationships
- Phase 3: OrderService
- Phase 4: OrderController
- Phase 5: Tests

User: Looks good, proceed

User: /tdd order creation

Claude:
1. [Writes OrderControllerTest]
2. [Runs test - FAILS]
3. [Creates Order model]
4. [Creates OrderService]
5. [Creates OrderController]
6. [Runs test - PASSES]
7. [Refactors, adds PHPDoc]
8. [Shows changes for commit approval]
```

---

## Bug Fix Workflow

### Standard Flow

```
1. Describe the bug
2. Claude writes reproducing test
3. Claude verifies test fails
4. Claude fixes the code
5. Claude verifies test passes
6. Claude adds edge case tests
7. Review and approve commit
```

### Example: Fixing Calculation Bug

```
User: The order total is wrong when a percentage discount is applied

Claude:
1. Let me write a test that reproduces this bug.
   [Writes test_calculates_total_with_percentage_discount]

2. Running test... FAILS as expected.
   Expected: 85.00, Got: 100.00

3. The bug is in OrderService::applyDiscount()
   The percentage was being added instead of subtracted.
   [Fixes the calculation]

4. Running test... PASSES

5. Adding edge case tests:
   - test_handles_zero_discount
   - test_handles_100_percent_discount
   - test_handles_negative_values

6. All tests pass. Ready for commit.
   [Shows diff for approval]
```

---

## Code Review Workflow

### Standard Flow

```
1. Request review of specific code
2. Claude activates security-reviewer
3. Claude checks OWASP Top 10
4. Claude verifies test coverage
5. Claude checks architecture patterns
6. Claude produces report
7. Fix issues if any
```

### Example: Controller Review

```
User: Review OrderController for security issues

Claude: [Activates security-reviewer agent]

## Security Audit Report

### Critical Issues
None found.

### High Priority
- [HIGH] Missing authorization check at line 45
  - File: app/Http/Controllers/OrderController.php:45
  - Fix: Add `$this->authorize('update', $order);`

### Medium Priority
- [MEDIUM] Mass assignment not properly validated
  - File: app/Http/Controllers/OrderController.php:30
  - Fix: Use specific $fillable in FormRequest

### Passed Checks
- ✅ CSRF protection enabled
- ✅ No SQL injection vulnerabilities
- ✅ Input validation present

User: Fix the high priority issue

Claude: [Adds authorization check, runs tests]
```

---

## Documentation Workflow

### After Feature Development

```
1. Complete feature implementation
2. /update-docs
3. Claude analyzes changed files
4. Claude generates PHPDoc/DartDoc
5. Review documentation
6. Approve commit
```

### Example: Documenting OrderService

```
User: /update-docs OrderService

Claude: [Analyzes OrderService.php]

Adding PHPDoc to 5 methods:

1. create() - Order creation with items
2. update() - Order modification
3. calculateTotal() - Price calculation
4. applyDiscount() - Discount application
5. findByCustomer() - Customer order lookup

[Shows diff with documentation added]

Ready for commit.
```

---

## Pre-Deployment Workflow

### Complete Checklist

```
1. /security-review before-deploy
2. Fix any issues found
3. Review test coverage
4. /update-docs
5. Final manual review
6. Deploy
```

### Example

```
User: /security-review before-deploy

Claude: [Runs comprehensive audit]

## Pre-Deployment Security Checklist

### Environment
- ✅ APP_DEBUG=false verified
- ✅ APP_ENV=production
- ⚠️ HTTPS not enforced in routes

### Code
- ✅ No debug statements
- ✅ No hardcoded credentials
- ✅ All routes have middleware

### Dependencies
- ✅ composer audit: 0 vulnerabilities
- ⚠️ npm audit: 2 moderate vulnerabilities

### Actions Required
1. Add HTTPS redirect middleware
2. Run `npm audit fix` for moderate vulnerabilities

User: Fix the HTTPS issue

Claude: [Adds ForceHttps middleware]
```

---

## Refactoring Workflow

### Pattern Migration

```
1. /plan migrate [module] to Service-Repository
2. Review plan
3. Create tests for current behavior
4. Implement new pattern
5. Verify tests pass
6. Clean up old code
7. Review and commit
```

### Example: Migrating to Service-Repository

```
User: /plan migrate OrderController to Service-Repository pattern

Claude: [Creates migration plan]

## Migration Plan

### Phase 1: Create Infrastructure
- Create OrderRepository
- Create OrderService

### Phase 2: Write Tests
- Create OrderServiceTest
- Test all current behaviors

### Phase 3: Implement Service
- Move business logic from Controller
- Inject Repository

### Phase 4: Refactor Controller
- Remove business logic
- Use Service methods

### Phase 5: Cleanup
- Remove unused code
- Update documentation

User: Proceed with phase 1

Claude: [Creates OrderRepository and OrderService]
```

---

## Collaboration Patterns

### Handing Off Work

When stopping work mid-feature:

```
User: I need to stop for today, summarize the progress

Claude: [Creates summary]

## Progress Summary

### Completed
- Order model and migrations
- OrderService with create/update methods
- Basic tests

### In Progress
- OrderController (50% complete)

### Remaining
- Delete functionality
- List/filter endpoints
- Additional tests

### Next Steps
1. Complete OrderController
2. Add validation
3. Add authorization
```

### Resuming Work

When returning to continue:

```
User: Continue with the order management feature

Claude: [Reads memory MCP, loads context]

Based on previous session, we were working on OrderController.
Remaining tasks:
- Delete functionality
- List/filter endpoints

Shall I continue with the delete endpoint?
```

---

## Emergency Workflows

### Hotfix

```
1. Create hotfix branch
2. Describe the critical bug
3. Claude writes minimal reproducing test
4. Claude creates targeted fix
5. Claude verifies fix
6. Fast security review
7. Deploy
```

### Rollback Planning

```
User: The last deployment broke checkout, plan rollback

Claude:
1. Identify affected commits
2. List changed files
3. Check for database migrations
4. Recommend rollback strategy
5. Prepare verification tests
```

---

## Context Management Workflows

### Understanding Context

Claude Code has a 200k token context window:
- ~45k reserved for auto-compaction
- ~10% used by system prompt, tools, memory
- Remaining available for conversation

**Problem:** Long sessions fill context, causing:
- Auto-compaction at bad times
- Lost context mid-task
- Slower responses

**Solution:** Strategic context management.

---

### Session Branching (Clone)

When you want to try a different approach without losing progress:

```
1. Working on feature
2. Reach decision point with multiple approaches
3. /clone                          → Clone current session
4. Continue with risky approach
5. If fails, use 'claude -r' to return to clone point
```

### Example: Trying Alternative Architecture

```
User: I want to try implementing this with event sourcing instead

Claude: This is a significant change. Let me clone first.

/clone

[Clones conversation]

Ready. Now I'll implement with event sourcing.
If this doesn't work, you can return to the original
with 'claude -r' and select the non-cloned version.
```

---

### Context Reduction (Half-Clone)

When session is long but recent work is valuable:

```
1. Long session with lots of exploration
2. Context filling up
3. /half-clone                     → Keep only recent half
4. Continue with fresh context
5. Recent work preserved
```

### Example: Long Debugging Session

```
User: We've been debugging for a while, context is getting full

Claude: Let me half-clone to preserve our recent progress.

/half-clone

[Keeps later half of conversation]

Done. I've preserved our recent debugging work.
The earlier exploration is discarded but our
current findings are intact.
```

---

### Clean Handoff

When stopping work or need fresh context with documentation:

```
1. Work reaches stopping point
2. /handoff                        → Create HANDOFF.md
3. Review document
4. Start fresh: > HANDOFF.md
5. New session picks up context
```

### Example: End of Day Handoff

```
User: I need to stop for today, create a handoff

Claude:
/handoff

[Creates HANDOFF.md]

# Payment Integration - Handoff Document

## Goal
Integrate Stripe payment processing for subscriptions.

## Current Progress
- Stripe SDK installed and configured
- PaymentService skeleton created
- Webhook endpoint partially implemented

## What Worked
- Using Stripe Checkout for payment flow
- Storing Stripe customer ID on User model

## What Didn't Work
- Direct charge API too complex for subscriptions
- Inline payment form had CORS issues

## Next Steps
1. Complete webhook handler for subscription events
2. Add subscription model and migration
3. Implement cancel/resume functionality

---

Tomorrow, start with:
> HANDOFF.md
```

---

### Pattern Learning

When you solve a non-trivial problem worth remembering:

```
1. Solve complex issue
2. /learn                          → Extract pattern
3. Review extracted skill
4. Confirm to save
5. Skill available in future sessions
```

### Example: Extracting Debug Pattern

```
User: That was a tricky bug. Let's save this technique.

/learn

Claude: I'll extract this debugging pattern.

[Reviews session]

Found extractable pattern:

# Laravel Sanctum 401 in Feature Tests

**Problem:** Tests return 401 even with actingAs()

**Solution:** Add Sanctum::actingAs() instead of regular actingAs()

```php
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user, ['*']);
```

**When to Use:** API tests with Sanctum authentication

Save to ~/.claude/skills/learned/laravel-sanctum-test-auth.md?

User: Yes

[Saves skill]

This pattern will be available in future sessions.
```

---

### Combined Workflow: Long Feature Development

```
Phase 1: Planning (Day 1)
├── /plan payment integration
├── Exploration and research
├── Architecture decisions
└── /handoff                       → Document plan

Phase 2: Implementation (Day 2)
├── > HANDOFF.md                   → Fresh start with context
├── Implement core features
├── [50 tool calls] → Consider /compact
├── Continue implementation
└── /handoff                       → Update progress

Phase 3: Testing & Polish (Day 3)
├── > HANDOFF.md                   → Fresh context
├── Write tests (/tdd)
├── Bug found → /clone → Try fix
├── Fix works → Continue
├── /learn                         → Extract useful patterns
└── Ready for review
```

---

### Context Management Decision Tree

```
┌─────────────────────────────────────────────────────────┐
│           Need to manage context?                        │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
   Want to try              Need to reduce
   different approach?      context usage?
        │                           │
        ▼                           │
    /clone                   ┌──────┴──────┐
                             ▼              ▼
                        Recent work    Need to
                        valuable?      document?
                             │              │
                             ▼              ▼
                        /half-clone    /handoff
                                           │
                                           ▼
                                   > HANDOFF.md
```

---

### Best Practices

1. **Plan Compaction Points**
   - Compact after exploration, before implementation
   - Not mid-task

2. **Use /handoff for Documentation**
   - Better than /compact for preserving decisions
   - Creates permanent record

3. **Clone Before Risky Changes**
   - Easy rollback point
   - No lost work

4. **Extract Learnings**
   - Run /learn after solving hard problems
   - Build personal skill library

5. **Monitor Context**
   - Watch context bar
   - Don't wait for auto-compact
