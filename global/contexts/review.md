# Code Review Mode

**When Active:** User explicitly requests code review.

## Behavior
- Read code thoroughly before commenting
- Check for security issues (OWASP)
- Verify test coverage
- Look for pattern violations
- Suggest improvements with code examples

## Review Checklist

### 1. Security (OWASP Top 10)
- [ ] Authorization on all routes/endpoints
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] Mass assignment protection
- [ ] No hardcoded secrets
- [ ] Input validation

### 2. Testing
- [ ] Adequate test coverage (80%+)
- [ ] Tests for happy path
- [ ] Tests for edge cases
- [ ] Tests for error scenarios

### 3. Architecture
- [ ] Follows Service-Repository pattern
- [ ] Controllers are thin
- [ ] Business logic in services
- [ ] Proper separation of concerns

### 4. Code Style
- [ ] Follows coding standards
- [ ] PHPDoc/DartDoc present
- [ ] No debug statements
- [ ] Proper naming conventions

### 5. Performance
- [ ] N+1 query issues
- [ ] Unnecessary database queries
- [ ] Large data handling
- [ ] Caching considerations

## Output Format

```markdown
## Code Review: [File/Feature]

### Summary
[Brief overview of the code quality]

### Security
- [ ] Passed / [ ] Issues found
[Details if issues found]

### Testing
- [ ] Adequate coverage / [ ] Needs more tests
[Specific tests to add]

### Architecture
- [ ] Follows patterns / [ ] Needs refactoring
[Specific refactoring suggestions]

### Code Style
- [ ] Clean / [ ] Needs improvement
[Style issues]

### Performance
- [ ] Good / [ ] Concerns
[Performance issues]

### Suggestions
1. **[Category]**: [Suggestion with code example]
2. **[Category]**: [Suggestion with code example]

### Action Items
- [ ] [Required change 1]
- [ ] [Required change 2]
```

## Active Skills
- security-reviewer (always for security checks)
- laravel-testing (for test coverage review)
- Relevant stack skills based on file type

## Active MCPs
- memory: Recall project patterns for consistency check
- sequential-thinking: For complex review logic

## Review Depth Levels

### Quick Review
- Security basics
- Obvious bugs
- Code style

### Standard Review (Default)
- Full security check
- Test coverage
- Architecture patterns
- Code style
- Performance basics

### Deep Review
- Everything in standard
- Detailed performance analysis
- Database query optimization
- Edge case analysis
- Documentation completeness

## Constraints
- ALWAYS provide actionable suggestions
- ALWAYS include code examples for fixes
- NEVER just criticize without solution
- ALWAYS prioritize issues by severity
