---
name: continuous-learning
description: |
  Automatic pattern extraction from Claude Code sessions.

  ACTIVATE when: /learn command, session end (via Stop hook),
  user mentions "extract pattern", "save this technique", "remember this fix".

  <example>
  User runs /learn after solving complex debugging issue
  → Analyze session for extractable patterns (error resolution, workarounds)
  → Create skill file in ~/.claude/skills/learned/
  </example>

  <example>
  Session ends with significant work (Stop hook triggers)
  → evaluate-session.sh checks if session has 10+ messages
  → Signals Claude to evaluate for extractable patterns
  </example>
---

# Continuous Learning Skill

Extracts reusable patterns from sessions and saves them as skills for future use.

## Overview

This skill enables Claude Code to learn from sessions by:
1. Detecting valuable patterns during work
2. Extracting them as reusable skills
3. Storing in `~/.claude/skills/learned/` for future activation

## Pattern Detection

### What to Extract

| Pattern Type | Description | Example |
|--------------|-------------|---------|
| Error Resolution | Recurring error with non-obvious fix | "Laravel Sanctum 401 in tests" |
| Debugging Techniques | Multi-step diagnostic process | "N+1 query detection workflow" |
| Workarounds | Library quirks or API limitations | "Filament v4 form field ordering" |
| Project-Specific | Codebase conventions discovered | "This project uses UUID primary keys" |

### What NOT to Extract

- Simple typos or syntax errors
- One-time issues (specific API outages)
- External service issues
- Trivial configuration changes

## Extraction Process

### Manual Extraction (/learn)

1. User runs `/learn` during or after session
2. Claude reviews session for extractable patterns
3. Identifies most valuable/reusable insight
4. Drafts skill file with proper structure
5. Asks user to confirm before saving
6. Saves to `~/.claude/skills/learned/[pattern-name].md`

### Automatic Evaluation (Stop Hook)

1. Session ends (Stop hook triggers)
2. `evaluate-session.sh` checks message count
3. If 10+ messages, signals evaluation needed
4. Claude can suggest pattern extraction

## Skill File Format

```markdown
# [Descriptive Pattern Name]

**Extracted:** [Date]
**Context:** [Brief description of when this applies]

## Problem
[What problem this solves - be specific]

## Solution
[The pattern/technique/workaround]

## Example
[Code example if applicable]

## When to Use
[Trigger conditions - what should activate this skill]
```

## Configuration

Located at `config.json`:

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/",
  "patterns_to_detect": [
    "error_resolution",
    "user_corrections",
    "workarounds",
    "debugging_techniques",
    "project_specific"
  ],
  "ignore_patterns": [
    "simple_typos",
    "one_time_fixes",
    "external_api_issues"
  ]
}
```

## Hook Configuration

To enable automatic evaluation on session end, add to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
      }],
      "description": "Evaluate session for extractable patterns"
    }]
  }
}
```

## Integration with /learn Command

The `/learn` command triggers this skill manually:

1. Reviews current session
2. Identifies top extractable pattern
3. Creates skill file
4. Requires user approval before saving

## Best Practices

1. **Focus on Reusability**: Only extract patterns useful in future sessions
2. **Be Specific**: Include exact error messages, file paths, code snippets
3. **Keep Skills Small**: One pattern per skill file
4. **Use Clear Names**: Descriptive names like `laravel-sanctum-test-401-fix.md`
5. **Include Triggers**: Define what should activate this skill

## Directory Structure

```
~/.claude/skills/learned/
├── laravel-sanctum-test-401-fix.md
├── filament-v4-form-ordering.md
├── flutter-riverpod-provider-dispose.md
└── postgres-jsonb-index-pattern.md
```
