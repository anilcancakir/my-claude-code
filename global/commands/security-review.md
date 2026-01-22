---
description: "Run OWASP-based security audit on codebase. Checks for vulnerabilities and provides fix recommendations."
---

# /security-review Command

Perform comprehensive security audit.

## What This Command Does
1. Activates the `security-reviewer` agent
2. Scans codebase for OWASP Top 10 vulnerabilities
3. Checks Laravel-specific security patterns
4. Runs dependency audits
5. Produces actionable report

## Usage
```
/security-review [scope]
```

## Examples
```
/security-review                    # Full project audit
/security-review app/Http           # Audit controllers only
/security-review OrderController    # Audit specific file
/security-review before-deploy      # Pre-deployment checklist
```

## Audit Scope

### Full Audit (Default)
- OWASP Top 10 checklist
- Dependency vulnerabilities
- Configuration review
- Code pattern analysis

### Targeted Audit
- Specific directories or files
- Focus on recent changes
- Pre-deployment verification

## Checks Performed

### A01: Broken Access Control
```bash
# Find routes without middleware
grep -r "Route::" routes/ | grep -v "middleware"

# Find controllers without authorization
grep -rL "authorize\|can\|Gate::" app/Http/Controllers/
```

### A02: Cryptographic Failures
```bash
# Check for hardcoded secrets
grep -r "password\s*=\s*['\"]" --include="*.php" app/
grep -r "api_key\s*=\s*['\"]" --include="*.php" app/

# Verify .env is gitignored
grep ".env" .gitignore
```

### A03: Injection
```bash
# Find raw SQL queries
grep -r "DB::raw\|whereRaw\|selectRaw" --include="*.php" app/

# Find unescaped Blade output
grep -r "{!!\s*\$" --include="*.blade.php" resources/views/
```

### A04: Insecure Design
```bash
# Check for empty $guarded
grep -r "guarded\s*=\s*\[\s*\]" --include="*.php" app/Models/

# Find missing $fillable
grep -rL "\$fillable" app/Models/*.php
```

### A05: Security Misconfiguration
```bash
# Check APP_DEBUG
grep "APP_DEBUG" .env

# Check CORS configuration
cat config/cors.php
```

### A06: Vulnerable Components
```bash
# Composer audit
composer audit

# NPM audit
npm audit
```

## Output Format

```markdown
## Security Audit Report

**Scope**: [Full project / Specific path]
**Date**: [Current date]

### Summary
| Severity | Count |
|----------|-------|
| Critical | X |
| High | X |
| Medium | X |
| Low | X |

### Critical Issues

#### [CRITICAL] SQL Injection Risk
- **File**: `app/Repositories/OrderRepository.php:45`
- **Code**:
  ```php
  DB::raw("SELECT * FROM orders WHERE id = $id")
  ```
- **Risk**: User input directly in SQL query
- **Fix**:
  ```php
  Order::where('id', $id)->first();
  ```

### High Priority Issues

#### [HIGH] Missing Authorization
- **File**: `app/Http/Controllers/OrderController.php:30`
- **Risk**: No policy check before update
- **Fix**:
  ```php
  $this->authorize('update', $order);
  ```

### Medium Priority Issues
...

### Low Priority Issues
...

### Passed Checks
- ✅ CSRF protection enabled
- ✅ .env in .gitignore
- ✅ Passwords using bcrypt
- ✅ No hardcoded credentials
- ✅ composer audit passed

### Recommendations
1. [Recommendation]
2. [Recommendation]
```

## Pre-Deployment Checklist

When running `/security-review before-deploy`:

```markdown
## Pre-Deployment Security Checklist

### Environment
- [ ] APP_DEBUG=false
- [ ] APP_ENV=production
- [ ] HTTPS enforced
- [ ] Secure session configuration

### Code
- [ ] No debug statements (dd, dump)
- [ ] No hardcoded credentials
- [ ] All routes have proper middleware
- [ ] All controllers use authorization

### Dependencies
- [ ] composer audit clean
- [ ] npm audit clean
- [ ] All packages up to date

### Configuration
- [ ] CORS properly configured
- [ ] Rate limiting enabled
- [ ] Security headers set
```

## Constraints
- ALWAYS check OWASP Top 10 issues
- ALWAYS provide specific file paths and line numbers
- ALWAYS suggest concrete fixes with code examples
- NEVER skip dependency audit
- NEVER approve deployment without clean audit
