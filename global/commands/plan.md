---
description: "Create implementation plan for a feature or task. Activates planner agent for architecture design."
---

# /plan Command

Create detailed implementation plan before coding.

## What This Command Does
1. Activates the `planner` agent
2. Analyzes existing codebase
3. Creates phased implementation plan
4. Identifies risks and dependencies

## Usage
```
/plan [feature or task description]
```

## Examples
```
/plan payment integration with Stripe
/plan user role management system
/plan migrate orders to new schema
/plan add real-time notifications
```

## Workflow

### 1. Requirement Analysis
- Understand the task scope
- Identify affected areas
- List questions for clarification

### 2. Codebase Discovery
- Read existing patterns
- Find related files
- Understand current architecture

### 3. Architecture Design
- Propose solution aligned with patterns
- Consider Service-Repository structure
- Plan database changes if needed
- Design API endpoints if needed

### 4. Task Breakdown
- Create ordered list of tasks
- Identify dependencies
- Add verification steps

### 5. Risk Assessment
- Identify potential issues
- Propose mitigations
- Note areas needing extra testing

## Output Format

```markdown
# Implementation Plan: [Feature Name]

## Summary
[1-2 sentence overview]

## Prerequisites
- [ ] [Prerequisite 1]
- [ ] [Prerequisite 2]

## Phase 1: [Phase Name]

### Tasks
1. **[Task]**
   - File: `path/to/file.php`
   - Description: [What to do]

2. **[Task]**
   - Files: `path/to/file1.php`, `path/to/file2.php`
   - Description: [What to do]

### Verification
- [ ] [How to verify this phase is complete]

## Phase 2: [Phase Name]

### Tasks
...

### Verification
...

## Database Changes
```sql
-- Migration: create_xxx_table
CREATE TABLE xxx (
    ...
);
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/xxx | [Description] |
| GET | /api/xxx | [Description] |

## Files to Create/Modify
| File | Action | Purpose |
|------|--------|---------|
| app/Services/XxxService.php | Create | Business logic |
| app/Http/Controllers/XxxController.php | Create | HTTP handling |
| tests/Feature/XxxTest.php | Create | Feature tests |

## Risks
| Risk | Impact | Mitigation |
|------|--------|------------|
| [Risk] | [High/Medium/Low] | [How to mitigate] |

## Questions
- [ ] [Question for clarification]
```

## Tech Stack Considerations

### Laravel
- Always use Service-Repository pattern
- Controllers should be thin
- Use FormRequest for validation
- Use Resources for API responses
- Events for side effects

### Flutter
- Feature-first directory structure
- Separate data/domain/presentation
- Use repository pattern for data access
- State management considerations

## Constraints
- NEVER include time estimates
- ALWAYS reference specific file paths
- ALWAYS consider existing project patterns
- ALWAYS include verification steps
- NEVER start coding until plan is approved
