# Daily Usage Guide

How to use everything-my-claude-code in your daily workflow.

## Starting a Session

### 1. Open Claude Code
```bash
cd /path/to/your/project
claude
```

### 2. Claude Automatically
- Reads project CLAUDE.md
- Loads relevant skills based on file context
- Applies golden rules
- Uses MCP servers proactively

## Model Selection

Choose the right model for your task:

| Task Type | Model | Why |
|-----------|-------|-----|
| Exploration/search | Haiku | Fast, cheap, good enough for finding files |
| Simple edits | Haiku | Single-file changes, clear instructions |
| Multi-file implementation | Sonnet | Best balance for coding |
| Complex architecture | Opus | Deep reasoning needed |
| PR reviews | Sonnet | Understands context, catches nuance |
| Security analysis | Opus | Can't afford to miss vulnerabilities |
| Writing docs | Haiku | Structure is simple |
| Debugging complex bugs | Opus | Needs to hold entire system in mind |

### Quick Reference
- **Haiku**: Fast tasks, exploration, docs, simple edits
- **Sonnet**: Most coding tasks, reviews, TDD workflow
- **Opus**: Architecture, security, complex debugging

See `~/.claude/rules/model-selection.md` for detailed guidelines.

## Common Workflows

### Feature Development

1. **Plan the feature**:
   ```
   /plan add user notification preferences
   ```

2. **Start TDD workflow**:
   ```
   /tdd notification preferences feature
   ```

3. **Claude will**:
   - Write failing tests first
   - Implement minimal code to pass
   - Refactor while keeping tests green
   - Add PHPDoc/DartDoc
   - Run linter automatically

### Bug Fix

1. **Describe the bug**:
   ```
   The order total is incorrect when discount is applied
   ```

2. **Claude will**:
   - Write test that reproduces the bug
   - Fix the code
   - Verify test passes
   - Add edge case tests

### Code Review

1. **Request review**:
   ```
   Review the OrderController for security issues
   ```

2. **Claude will**:
   - Activate security-reviewer agent
   - Check OWASP Top 10
   - Verify authorization
   - Check for injection vulnerabilities
   - Produce detailed report

### Security Audit

1. **Run audit**:
   ```
   /security-review
   ```

2. **For pre-deployment**:
   ```
   /security-review before-deploy
   ```

### Documentation Update

1. **Update docs for changed files**:
   ```
   /update-docs
   ```

2. **Document specific class**:
   ```
   /update-docs OrderService
   ```

## Working with Skills

### Automatic Activation
Skills load automatically based on context:

| You're Working On | Skills Auto-Load |
|-------------------|------------------|
| `routes/api.php` | laravel-api-architect |
| `resources/views/` | laravel-fullstack, tailwindcss-design |
| `tests/` | laravel-testing |
| `.dart` files | flutter-design |
| UI discussion | web-design-mastery |

### Manual Skill Reference
You can reference skills:
```
Use the patterns from laravel-api-architect for this endpoint
```

## Working with MCP Servers

### Documentation Lookup (context7)
Claude automatically uses context7 for documentation:
```
How do I configure rate limiting in Laravel?
```

### Knowledge Persistence (memory)
Claude stores decisions in memory:
```
Remember: We decided to use UUIDs for all API resources
```

### Research (firecrawl)
Claude uses firecrawl for external research:
```
Research competitor payment implementations
```

## Git Operations

### Important: Approval Required
Git push and commit are blocked by hooks. Claude will:
1. Show changes summary
2. Ask for explicit approval
3. Only proceed after confirmation

### Commit Workflow
```
Commit my changes with a proper message
```

Claude will:
1. Run `git status` and `git diff`
2. Draft conventional commit message
3. Show staged files
4. Wait for your approval
5. Create commit after approval

## Contexts

### Development Mode (Default)
- Active coding
- TDD workflow
- Linting enabled

### Review Mode
Activate with:
```
Switch to review mode
```
Or:
```
Review this code
```

### Research Mode
Activate with:
```
Help me understand how authentication works in this codebase
```

## Tips

### 1. Let Claude Lead
Claude will automatically:
- Load relevant skills
- Use appropriate MCPs
- Follow TDD workflow
- Run linters

### 2. Be Direct
```
# Good
Add a payment webhook endpoint

# Less good
Can you please help me add a payment webhook endpoint?
```

### 3. Reference Existing Patterns
```
Create OrderService following the same pattern as UserService
```

### 4. Ask for Plans First
For complex features:
```
/plan payment integration
```

### 5. Trust the Tests
Let Claude write tests first. Don't skip TDD unless necessary.

## Common Commands Quick Reference

| Command | When to Use |
|---------|-------------|
| `/tdd [feature]` | Starting new feature development |
| `/plan [feature]` | Complex feature planning |
| `/security-review` | Before deployment or on request |
| `/update-docs` | After significant code changes |
| `/project-guide` | New project setup |
| `/brand-guide` | UI project setup |
| `/claude-init` | Initialize project config |

## Error Handling

### Blocked Command
If you see "BLOCKED" message:
- Dev/build commands are intentionally blocked
- Run them manually in another terminal

### Hook Failure
If hooks fail:
- Check that Pint/dart format is available
- Verify the file path is correct

### MCP Connection Issues
If MCPs aren't working:
- Check environment variables
- Verify MCP server installation
