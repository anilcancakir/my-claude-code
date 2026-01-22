# my-claude-code

Production-grade Claude Code configuration for Laravel and Flutter development.

A comprehensive setup system with specialized agents, skills, commands, and rules optimized for professional full-stack development.

## Features

### Tech Stack Optimized
- **Laravel 12+** (PHP 8.4+) with Service-Repository pattern
- **Flutter 3.x** (Dart 3+) with feature-first architecture
- **TailwindCSS v4** with Refactoring UI design principles
- **PostgreSQL**, **Redis** for data layer

### Golden Rules (Always Enforced)
- All code, comments, documentation in **English**
- **TDD by default** (RED → GREEN → REFACTOR)
- **PHPDoc/DartDoc** required for public APIs
- **Linting** auto-runs (Pint for PHP, dart format for Dart)
- **Git operations** require explicit user approval
- **No auto-run** of dev/serve/build commands

### Model Selection Guide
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

## What's Included

### Commands (11)
| Command | Purpose |
|---------|---------|
| `/project-guide` | Create PROJECT.md (project definition) |
| `/brand-guide` | Create BRAND.md (brand guidelines) |
| `/claude-init` | Create CLAUDE.md + project config |
| `/tdd` | Test-driven development workflow |
| `/plan` | Implementation planning |
| `/security-review` | OWASP security audit |
| `/update-docs` | Update API documentation |
| `/clone` | Clone conversation for branching |
| `/half-clone` | Clone later half (reduce context) |
| `/handoff` | Create HANDOFF.md for session handoff |
| `/learn` | Extract reusable patterns from session |

### Agents (4)
| Agent | Model | Purpose |
|-------|-------|---------|
| `planner` | Opus | Complex architecture planning |
| `security-reviewer` | Opus | OWASP + Laravel security audit |
| `tdd-guide` | Sonnet | TDD workflow enforcement |
| `doc-updater` | Haiku | PHPDoc/DartDoc generation |

### Skills (12)
| Skill | Focus |
|-------|-------|
| `laravel-api-architect` | Service-Repository, API patterns, Sanctum/Passport |
| `laravel-fullstack` | Blade, Alpine.js, TailwindCSS integration |
| `laravel-infrastructure` | Horizon, Octane, Reverb, Redis |
| `laravel-packages` | Filament v4, Debugbar, SEOTools |
| `laravel-testing` | PHPUnit, Dusk patterns |
| `flutter-design` | Material 3, theming, ColorScheme |
| `web-design-mastery` | Refactoring UI principles |
| `tailwindcss-design` | Tailwind implementation patterns |
| `mobile-app-design-mastery` | Mobile Refactoring UI |
| `project-initialization` | PROJECT.md, BRAND.md templates |
| `continuous-learning` | Pattern extraction from sessions |
| `strategic-compact` | Smart compaction suggestions |

### Rules (7)
| Rule | Contents |
|------|----------|
| `security.md` | OWASP Top 10 + Laravel security |
| `coding-style.md` | PHP 8.4+, Dart 3+, OOP, PHPDoc/DartDoc |
| `testing.md` | TDD default, 80% coverage |
| `git-workflow.md` | Conventional commits, approval required |
| `patterns.md` | API response format, Service-Repository |
| `auto-resources.md` | MCP and Skill auto-activation |
| `model-selection.md` | Task-based model selection guide |

### MCP Servers
| MCP | Purpose |
|-----|---------|
| `context7` | Documentation lookup |
| `memory` | Knowledge graph persistence |
| `firecrawl` | Web scraping, research |
| `skillsmp` | Skills marketplace |
| `sequential-thinking` | Complex reasoning |

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/anilcancakir/my-claude-code.git
cd my-claude-code
```

### 2. Backup Existing Config (if any)

```bash
[ -d ~/.claude ] && mv ~/.claude ~/.claude.backup.$(date +%Y%m%d)
```

### 3. Install

```bash
# Copy all configuration to ~/.claude/
cp -r global/* ~/.claude/

# Copy scripts directory
cp -r global/scripts ~/.claude/
```

### 4. (Optional) Configure MCP Servers

```bash
cp mcp-config/claude.json ~/.claude.json

# Add API keys to your shell config
echo 'export FIRECRAWL_API_KEY="your_key"' >> ~/.zshrc
source ~/.zshrc
```

### 5. Start Using

```bash
cd /path/to/your/project
claude
```

See [SETUP.md](./SETUP.md) for detailed installation and configuration.

## Project Templates

Ready-to-use templates for new projects:

```bash
# Laravel API
cp templates/laravel-api/CLAUDE.md /path/to/project/
cp -r templates/laravel-api/.claude /path/to/project/

# Laravel Fullstack
cp templates/laravel-fullstack/CLAUDE.md /path/to/project/
cp -r templates/laravel-fullstack/.claude /path/to/project/

# Flutter App
cp templates/flutter-app/CLAUDE.md /path/to/project/
cp -r templates/flutter-app/.claude /path/to/project/

# Flutter Plugin
cp templates/flutter-plugin/CLAUDE.md /path/to/project/
cp -r templates/flutter-plugin/.claude /path/to/project/
```

## Repository Structure

```
my-claude-code/
├── README.md                    # This file
├── SETUP.md                     # Detailed installation guide
│
├── global/                      # → ~/.claude/
│   ├── CLAUDE.md               # User-level config
│   ├── settings.json           # Hooks (format, lint, git blocks)
│   ├── agents/                 # 4 specialized agents
│   ├── commands/               # 11 slash commands
│   ├── skills/                 # 12 domain skills
│   ├── rules/                  # 7 rule files
│   ├── contexts/               # 3 context modes
│   └── scripts/                # Clone/half-clone scripts
│
├── templates/                   # Project templates
│   ├── laravel-api/
│   ├── laravel-fullstack/
│   ├── flutter-app/
│   └── flutter-plugin/
│
├── mcp-config/                  # MCP server config
│   └── claude.json
│
└── docs/                        # Documentation
    ├── usage.md                # Daily usage guide
    ├── commands.md             # Command reference
    └── workflows.md            # Workflow documentation
```

## Documentation

- [SETUP.md](./SETUP.md) - Complete installation guide
- [docs/usage.md](./docs/usage.md) - Daily usage guide
- [docs/commands.md](./docs/commands.md) - Command reference
- [docs/workflows.md](./docs/workflows.md) - Workflow documentation

## Context Management

Manage long sessions effectively:

| Command | Use Case |
|---------|----------|
| `/clone` | Try different approach without losing progress |
| `/half-clone` | Reduce context while keeping recent work |
| `/handoff` | Document state for fresh session |
| `/learn` | Extract reusable patterns as skills |

## Updating

```bash
cd /path/to/my-claude-code
git pull

# Re-copy updated files
cp -r global/* ~/.claude/
```

## Customization

### Modify for Your Stack
Edit `global/CLAUDE.md` to adjust:
- Tech stack preferences
- Response style
- MCP server usage
- Skill activation rules

### Add Custom Skills
Create new skills in `global/skills/your-skill/`:
```
your-skill/
├── SKILL.md           # Skill definition with frontmatter
└── references/        # Deep knowledge files
    └── topic.md
```

### Add Custom Commands
Create command in `global/commands/your-command.md`:
```yaml
---
description: "Brief description for /help"
---

# Command instructions here
```

## Credits

Inspired by [everything-claude-code](https://github.com/anthropics/claude-code) with customizations for Laravel/Flutter development workflow.

## License

MIT License - Feel free to use and modify for your own workflow.
