# Model Selection Guide

Guidelines for selecting the appropriate Claude model based on task complexity.

## Model Overview

| Model | Strengths | Cost | Speed |
|-------|-----------|------|-------|
| **Opus** | Deep reasoning, complex architecture, security | Highest | Slowest |
| **Sonnet** | Balanced coding, multi-file changes, reviews | Medium | Medium |
| **Haiku** | Fast operations, simple tasks, exploration | Lowest | Fastest |

## Task-Based Selection Matrix

| Task Type | Model | Rationale |
|-----------|-------|-----------|
| Exploration/search | Haiku | Fast, cheap, good enough for finding files |
| Simple edits | Haiku | Single-file changes, clear instructions |
| Multi-file implementation | Sonnet | Best balance for coding |
| Complex architecture | Opus | Deep reasoning needed |
| PR reviews | Sonnet | Understands context, catches nuance |
| Security analysis | Opus | Can't afford to miss vulnerabilities |
| Writing docs | Haiku | Structure is simple |
| Debugging complex bugs | Opus | Needs to hold entire system in mind |

## Agent Model Assignments

Based on the task matrix, agents should use:

| Agent | Model | Reasoning |
|-------|-------|-----------|
| planner | Opus | Complex architecture decisions |
| security-reviewer | Opus | Cannot miss vulnerabilities |
| tdd-guide | Sonnet | Multi-file implementation |
| doc-updater | Haiku | Documentation structure is simple |

## When to Override

### Use Opus When:
- Designing system architecture
- Security-critical code review
- Debugging multi-component issues
- Making decisions with long-term impact
- Understanding complex existing codebases

### Use Sonnet When:
- Implementing features across multiple files
- Refactoring with pattern changes
- Code review for quality/style
- Test writing and TDD workflow
- API design and implementation

### Use Haiku When:
- File exploration and search
- Simple bug fixes (typos, obvious errors)
- Documentation generation
- Single-file edits with clear instructions
- Repetitive tasks with established patterns

## Cost Optimization Tips

1. **Start with Haiku** for exploration, switch to higher models when needed
2. **Use Sonnet** as default for most coding tasks
3. **Reserve Opus** for architecture, security, and complex debugging
4. **Batch similar tasks** to reduce model switching overhead

## Subagent Model Selection

When spawning subagents via Task tool:

```yaml
# For exploration
subagent_type: Explore
model: haiku

# For implementation planning
subagent_type: Plan
model: opus

# For code implementation
subagent_type: general-purpose
model: sonnet
```

## Examples

### Haiku Appropriate
```
"Find all files that import OrderService"
"Fix the typo in the error message"
"Add PHPDoc to this method"
"Search for uses of deprecated function"
```

### Sonnet Appropriate
```
"Implement user authentication with JWT"
"Refactor OrderController to use Service pattern"
"Write tests for the payment module"
"Review this PR for code quality"
```

### Opus Appropriate
```
"Design the event sourcing architecture"
"Security audit before production deploy"
"Debug why orders randomly fail in production"
"Plan migration from monolith to microservices"
```

## Context Window Considerations

| Model | Context Window | Best For |
|-------|----------------|----------|
| Opus 4.5 | 200k tokens | Long conversations, complex reasoning |
| Sonnet 4.5 | 200k tokens | Balanced work sessions |
| Haiku | 200k tokens | Quick tasks, exploration |

All models share the same context window, so model selection should be based on task complexity, not context needs.
