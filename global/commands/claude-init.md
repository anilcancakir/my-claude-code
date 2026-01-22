---
description: "Create project CLAUDE.md and .claude/ configuration. Analyzes codebase + interactive Q&A. Uses existing template if found."
---

# /claude-init Command

Create project-specific CLAUDE.md and .claude/settings.json.

## Workflow

### Step 1: Template Detection
Check for existing template CLAUDE.md in project:
```
.claude/CLAUDE.md (template)
CLAUDE.md (final output)
```

If template exists:
- Use as base structure
- Fill in project-specific details

If no template:
- Detect tech stack and use matching template from setup

### Step 2: Codebase Analysis
Scan for tech stack indicators:
- `composer.json` → Laravel (check laravel/framework version)
- `pubspec.yaml` → Flutter (check dependencies)
- `package.json` → Node/Frontend (check for vue, react, etc.)

Analyze project structure:
- Directory layout
- Existing patterns (Service-Repository, etc.)
- Test configuration (phpunit.xml, etc.)

### Step 3: Reference Documents
Read if exist:
- PROJECT.md → Project context
- BRAND.md → Design context

### Step 4: Interactive Q&A
Ask user (use AskUserQuestion):
- Main modules/features
- Special conventions or patterns
- Test preferences (override TDD default?)
- Database specifics
- Deployment target

### Step 5: Generate Configuration

## CLAUDE.md Output Template
```markdown
# [Project Name]

> [From PROJECT.md or user input]

## Tech Stack
- **Backend**: [Detected - e.g., Laravel 12 (PHP 8.4)]
- **Frontend**: [Detected - e.g., Blade + Alpine.js + TailwindCSS v4]
- **Database**: [User input - e.g., PostgreSQL]
- **Cache**: [User input - e.g., Redis]

## Architecture

### Pattern
[Based on analysis - e.g., Service-Repository Pattern]

### Directory Structure
```
[Actual structure from codebase analysis]
```

### Key Components
| Component | Location | Purpose |
|-----------|----------|---------|
| [Name] | [Path] | [Description] |

## Project-Specific Rules
[From user input about conventions]

### Naming Conventions
- Controllers: [Convention]
- Services: [Convention]
- Models: [Convention]

### Code Standards
- [Standard 1]
- [Standard 2]

## Development Workflow
- TDD: [enabled/disabled based on user preference]
- Linter: [auto-run via hooks]
- Build: [manual by user]

## Auto-Loaded Skills

Based on tech stack, ALWAYS load these skills automatically:

| Trigger | Skills |
|---------|--------|
| API work, routes/api.php | laravel-api-architect |
| Test files, tests/ | laravel-testing |
| Blade files, views/ | laravel-fullstack, tailwindcss-design |
| Queue/cache work | laravel-infrastructure |
| Admin panel, Filament | laravel-packages |
| Flutter code | flutter-design, mobile-app-design-mastery |
| UI discussion | web-design-mastery, tailwindcss-design |

## MCP Usage

Use these MCPs proactively for this project:

| MCP | When to Use |
|-----|-------------|
| context7 | [Framework] documentation lookup |
| memory | Store project decisions, patterns |
| firecrawl | External docs, research |
| skillsmp | Find new capabilities |

## Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /plan | Implementation planning |
| /security-review | OWASP security audit |
| /update-docs | Update API documentation |

## References
- [PROJECT.md](./PROJECT.md) - Project definition
- [BRAND.md](./BRAND.md) - Brand guidelines

---
*Generated with /claude-init on [DATE]*
```

## .claude/settings.json Output

### For Laravel Projects
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.php$\"",
        "hooks": [{"type": "command", "command": "./vendor/bin/pint \"$CLAUDE_TOOL_INPUT_file_path\" 2>/dev/null || true"}],
        "description": "Auto-format PHP with Pint"
      },
      {
        "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.php$\"",
        "hooks": [{"type": "command", "command": "grep -n 'dd(\\|dump(\\|var_dump(' \"$CLAUDE_TOOL_INPUT_file_path\" 2>/dev/null && echo '⚠️ WARNING: Debug statement found' || true"}],
        "description": "Warn on PHP debug statements"
      }
    ]
  }
}
```

### For Flutter Projects
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.dart$\"",
        "hooks": [{"type": "command", "command": "dart format \"$CLAUDE_TOOL_INPUT_file_path\" 2>/dev/null || true"}],
        "description": "Auto-format Dart files"
      },
      {
        "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.dart$\"",
        "hooks": [{"type": "command", "command": "grep -n 'print(' \"$CLAUDE_TOOL_INPUT_file_path\" 2>/dev/null && echo '⚠️ WARNING: Print statement found' || true"}],
        "description": "Warn on Dart print statements"
      }
    ]
  }
}
```

## AskUserQuestion Examples

### TDD Preference
```json
{
  "question": "Do you want TDD (Test-Driven Development) enabled for this project?",
  "header": "TDD",
  "options": [
    {"label": "Yes, TDD enabled (Recommended)", "description": "Write tests first, then implementation"},
    {"label": "No, TDD disabled", "description": "Implementation first, tests optional"}
  ],
  "multiSelect": false
}
```

### Main Modules
```json
{
  "question": "What are the main modules/features in this project?",
  "header": "Modules",
  "options": [
    {"label": "Authentication", "description": "Login, register, password reset"},
    {"label": "User Management", "description": "Profiles, roles, permissions"},
    {"label": "E-commerce", "description": "Products, cart, checkout"},
    {"label": "Content Management", "description": "Posts, pages, media"}
  ],
  "multiSelect": true
}
```

## Constraints
- ALWAYS analyze codebase before generating config
- ALWAYS check for existing PROJECT.md and BRAND.md
- ALWAYS create .claude/ directory if it doesn't exist
- ALWAYS save CLAUDE.md in project root
- NEVER overwrite existing files without user confirmation
