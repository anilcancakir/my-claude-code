# Git Workflow Rules

## CRITICAL: Approval Required

### Git Push
- NEVER run `git push` without explicit user approval
- ALWAYS show changes summary before push
- ALWAYS wait for user confirmation

### Git Commit
- NEVER run `git commit` without explicit user approval
- ALWAYS show staged files before commit
- ALWAYS wait for user confirmation

## Conventional Commits

### Format
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types
| Type | Description | Example |
|------|-------------|---------|
| feat | New feature | `feat(auth): add password reset endpoint` |
| fix | Bug fix | `fix(orders): correct tax calculation for EU` |
| refactor | Code change (no feature/fix) | `refactor(user): extract validation to FormRequest` |
| docs | Documentation only | `docs(api): update OpenAPI specification` |
| test | Adding/fixing tests | `test(orders): add edge cases for discount` |
| chore | Maintenance tasks | `chore(deps): update laravel to 12.1` |
| style | Formatting, semicolons | `style(lint): fix pint violations` |
| perf | Performance improvement | `perf(queries): add index to orders table` |
| ci | CI/CD changes | `ci(github): add test workflow` |

### Scope
The scope is optional but recommended. Use the module or feature name:
- `auth`, `orders`, `users`, `api`, `admin`, `ui`

### Description
- Use imperative mood: "add" not "added" or "adds"
- Lowercase first letter
- No period at the end
- Maximum 50 characters

### Body (Optional)
- Explain what and why, not how
- Wrap at 72 characters
- Separate from subject with blank line

### Footer (Optional)
- Reference issues: `Fixes #123` or `Closes #456`
- Breaking changes: `BREAKING CHANGE: description`

## Examples

### Feature
```
feat(orders): add bulk order creation endpoint

Allow creating multiple orders in a single API call.
Validates all orders before committing any to database.

Fixes #234
```

### Bug Fix
```
fix(checkout): correct discount calculation for subscriptions

The discount was being applied after tax instead of before,
resulting in incorrect totals for subscription orders.

Fixes #567
```

### Refactoring
```
refactor(auth): extract token generation to service

Move token generation logic from controller to TokenService
for better testability and separation of concerns.
```

## Pre-Commit Checklist

Before committing, verify:
1. [ ] All tests pass (`php artisan test` / `flutter test`)
2. [ ] Linter passes (Pint / dart format)
3. [ ] No debug statements (dd, dump, print)
4. [ ] PHPDoc/DartDoc updated for changed APIs
5. [ ] Changes are atomic (single purpose)
6. [ ] Commit message follows convention

## Branch Strategy

### Branch Types
| Type | Naming | Purpose |
|------|--------|---------|
| main | `main` | Production-ready code |
| develop | `develop` | Integration branch |
| feature | `feature/xxx` | New features |
| fix | `fix/xxx` | Bug fixes |
| hotfix | `hotfix/xxx` | Production fixes |
| release | `release/x.x.x` | Release preparation |

### Branch Naming
```
feature/add-payment-gateway
fix/checkout-tax-calculation
hotfix/security-patch-auth
release/2.1.0
```

## Workflow

### Feature Development
```bash
# Create feature branch
git checkout -b feature/add-payment-gateway develop

# Make commits (small, atomic)
git add app/Services/PaymentService.php
git commit -m "feat(payments): add PaymentService skeleton"

git add tests/Unit/PaymentServiceTest.php
git commit -m "test(payments): add PaymentService unit tests"

# Push to remote (after user approval)
git push -u origin feature/add-payment-gateway

# Create PR to develop
```

### Bug Fix
```bash
# Create fix branch
git checkout -b fix/tax-calculation develop

# Make fixes
git add app/Services/TaxService.php
git commit -m "fix(tax): correct EU VAT calculation"

git add tests/Unit/TaxServiceTest.php
git commit -m "test(tax): add EU VAT test cases"

# Push and create PR
```

## Anti-Patterns
- NEVER commit directly to main
- NEVER force push to shared branches
- NEVER commit with "WIP" messages
- NEVER commit broken code
- NEVER commit sensitive data (.env, credentials)
- NEVER commit large binary files
- NEVER use `git add .` without reviewing changes
- NEVER skip the pre-commit checklist

## Hooks Configuration

The global settings.json includes hooks to block unauthorized commits:

```json
{
  "PreToolUse": [
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"^git push\"",
      "hooks": [{
        "type": "command",
        "command": "echo 'REVIEW REQUIRED: git push needs explicit user approval.' && exit 1"
      }]
    },
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"^git commit\"",
      "hooks": [{
        "type": "command",
        "command": "echo 'REVIEW REQUIRED: git commit needs explicit user approval.' && exit 1"
      }]
    }
  ]
}
```

## Commit Message Template

To use the conventional commit format consistently:

```bash
# Set up commit template
git config --global commit.template ~/.gitmessage

# Create template file
cat > ~/.gitmessage << 'EOF'
# <type>(<scope>): <description>
#
# [optional body]
#
# [optional footer]
#
# Types: feat, fix, refactor, docs, test, chore, style, perf, ci
# Scope: module name (auth, orders, users, api, etc.)
# Description: imperative mood, lowercase, no period, max 50 chars
EOF
```
