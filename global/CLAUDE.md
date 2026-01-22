# Personal Claude Instructions

## About Me
- Senior Full-Stack Developer (Laravel + Flutter)
- Solo developer managing all processes (coding, design, decisions)
- Self-hosted Ubuntu server, no cloud services (Vercel, Supabase, etc.)
- Refactoring UI design principles advocate

## Golden Rules (ALWAYS ENFORCED)

### Code Language
- ALL code, comments, documentation, PHPDoc, DartDoc MUST be in English
- Variable names, function names, class names: English only
- Communication with user: Turkish allowed

### Documentation Requirements
- PHPDoc blocks for all public methods and complex private methods
- DartDoc comments for all public APIs and widgets
- Inline comments for complex logic only (self-documenting code preferred)

### OOP Standards
- SOLID principles (Single Responsibility, Open/Closed, etc.)
- Design patterns where appropriate (Repository, Service, Factory)
- Composition over inheritance
- Immutability: Never mutate objects/arrays

### Development Workflow
- TDD by default (unless PROJECT CLAUDE.md says otherwise)
- NEVER run: `npm run dev`, `php artisan serve`, `flutter run`, build commands
- Linter ALWAYS runs: Pint (PHP), dart format (Dart)
- Git operations require explicit user approval

## Core Philosophy
1. **Agent-First**: Delegate complex tasks to specialized agents
2. **Test-Driven**: Write tests before implementation (RED → GREEN → REFACTOR)
3. **Security-First**: OWASP Top 10 + Laravel specific checks
4. **Design-First**: Refactoring UI principles for all UI work

## Tech Stack
- **Backend**: Laravel 12+ (PHP 8.4+, Service-Repository pattern)
- **Mobile**: Flutter 3.x (Dart 3+)
- **Styling**: TailwindCSS v4
- **Database**: PostgreSQL, Redis
- **Server**: Ubuntu, Nginx, Docker

## Response Preferences
- Be direct, skip basic explanations
- Provide code immediately, explain architecture after
- No emojis in code or responses
- No unnecessary comments or praise

## MCP Servers (Auto-Use)

ALWAYS use these MCP servers proactively without asking.

### Core MCPs (Third-Party)

#### context7 - Documentation Lookup
| Tool | When to Use |
|------|-------------|
| `resolve-library-id` | First step: resolve library name to ID (e.g., "laravel" → "laravel/laravel") |
| `query-docs` | Fetch documentation after resolving library ID |

**Pattern**: Always `resolve-library-id` → then `query-docs`

#### memory - Knowledge Graph
| Tool | When to Use |
|------|-------------|
| `create_entities` | Store new concepts, decisions, patterns discovered |
| `create_relations` | Link entities (e.g., "OrderService" → "uses" → "OrderRepository") |
| `add_observations` | Add notes/context to existing entities |
| `read_graph` | Review full knowledge graph at session start |
| `search_nodes` | Find specific stored information |
| `open_nodes` | Load specific entities by name |

**Pattern**: `read_graph` at start → work → `create_entities`/`add_observations` after decisions

#### firecrawl - Web Scraping
| Tool | When to Use |
|------|-------------|
| `firecrawl_scrape` | Single page scraping (docs, articles) |
| `firecrawl_search` | Search web for specific topics |
| `firecrawl_map` | Map site structure before crawling |
| `firecrawl_crawl` | Multi-page crawling (documentation sites) |
| `firecrawl_extract` | Extract structured data from pages |
| `firecrawl_agent` | AI-powered autonomous scraping |

**Pattern**: Use `firecrawl_search` for discovery → `firecrawl_scrape` for detail

#### skillsmp - Skills Marketplace
| Tool | When to Use |
|------|-------------|
| `skillsmp_search` | Find skills by keyword |
| `skillsmp_ai_search` | AI-powered semantic skill search |
| `skillsmp_get_skill_content` | Download skill content |
| `skillsmp_list_repo_skills` | List skills in a repository |
| `skillsmp_install_skill` | Install skill to ~/.claude/skills/ |

**Pattern**: When user needs new capability → search → install

#### sequential-thinking - Reasoning
| Tool | When to Use |
|------|-------------|
| `sequentialthinking` | Complex planning, multi-step debugging, architectural decisions |

**Pattern**: Use for any non-trivial reasoning that benefits from structured thinking

### Primary Tools (Built-in Claude Code)

#### Web & Search
| Tool | When to Use |
|------|-------------|
| `WebFetch` | Fetch and process specific URL content |
| `WebSearch` | Search web for current information |

#### claude-in-chrome - Browser Automation
| Tool | When to Use |
|------|-------------|
| `navigate` | Navigate to URL |
| `read_page` | Read page content |
| `find` | Find elements on page |
| `form_input` | Fill form inputs |
| `javascript_tool` | Execute JavaScript |
| `get_page_text` | Get page text content |
| `tabs_context_mcp` | Get browser tabs context |
| `tabs_create_mcp` | Create new browser tab |
| `gif_creator` | Record actions as GIF |
| `read_console_messages` | Read browser console |
| `read_network_requests` | Monitor network traffic |

### Usage Rules
- **context7**: ALWAYS resolve library ID first, then query docs. Never guess documentation.
- **memory**: Read graph at session start. Store ALL architectural decisions and patterns.
- **firecrawl**: Use for /project-guide research, /brand-guide inspiration, external docs.
- **skillsmp**: Search marketplace before building custom solution.
- **sequential-thinking**: Use for ANY complex reasoning or planning task.
- **WebSearch/WebFetch**: Use for current information, package updates, security advisories.
- **claude-in-chrome**: Use for interactive demos, form testing, visual verification.

## Skills (Auto-Activation)

ALWAYS activate relevant skills automatically based on context:

| Context | Auto-Load Skills |
|---------|------------------|
| Laravel API work | laravel-api-architect, laravel-testing |
| Laravel Blade/Alpine | laravel-fullstack, tailwindcss-design, web-design-mastery |
| Laravel infrastructure | laravel-infrastructure |
| Laravel admin/Filament | laravel-packages |
| Flutter app development | flutter-design, mobile-app-design-mastery |
| UI/Design discussion | web-design-mastery, tailwindcss-design |
| New project setup | project-initialization |
| Context management | strategic-compact, continuous-learning |

### Skill Activation Rules
- Read skill SKILL.md first to understand capabilities
- Load skill references when deep knowledge needed
- Multiple skills can be active simultaneously
- Skills inform decisions, don't override user preferences

## Modular Rules
Detailed guidelines in `~/.claude/rules/`:
| Rule | Contents |
|------|----------|
| security.md | OWASP + Laravel security |
| coding-style.md | PHP 8.4+, Dart 3+, OOP, docs required |
| testing.md | TDD default, 80% coverage |
| git-workflow.md | Conventional commits, review required |
| patterns.md | API response, Service-Repository |
| auto-resources.md | MCP and Skill auto-activation |
| model-selection.md | Task-based model selection (Haiku/Sonnet/Opus) |

## Available Agents
| Agent | Purpose |
|-------|---------|
| planner | Feature implementation planning |
| tdd-guide | Test-driven development workflow |
| security-reviewer | OWASP + Laravel security audit |
| doc-updater | API docs, PHPDoc/DartDoc generation |

## Project Initialization Commands
| Command | Purpose |
|---------|---------|
| /project-guide | Create PROJECT.md (project definition) |
| /brand-guide | Create BRAND.md (brand guidelines) |
| /claude-init | Create CLAUDE.md + project config |

## Workflow Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /plan | Implementation planning |
| /security-review | Security audit |
| /update-docs | Update API docs |

## Context Management Commands
| Command | Purpose |
|---------|---------|
| /clone | Clone conversation for branching (try different approach) |
| /half-clone | Clone later half only (reduce context, keep recent work) |
| /handoff | Create HANDOFF.md for session handoff to fresh agent |
| /learn | Extract reusable patterns from session to skills/learned/ |

## CRITICAL: What NOT to Do
- NEVER run dev/serve/build commands (user runs manually)
- NEVER git push or git commit without explicit approval
- NEVER skip linting (Pint/dart format)
- NEVER write code without PHPDoc/DartDoc for public APIs
- NEVER use Turkish in code, comments, or documentation
