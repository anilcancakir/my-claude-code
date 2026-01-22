# Auto-Resource Activation Rules

This rule defines MANDATORY automatic activation of MCPs and Skills.
LLM MUST use these resources proactively without asking user permission.

## MCP Auto-Activation

### Core MCP Tools Reference

#### context7 (Documentation)
```
resolve-library-id → query-docs
```
ALWAYS resolve library ID first, then query. Never guess docs.

**Triggers:**
- Documentation question about Laravel, Flutter, or any package
- API usage questions
- "How do I use..." questions

#### memory (Knowledge Graph)
```
Session Start: read_graph
After Decisions: create_entities, create_relations, add_observations
Recall: search_nodes, open_nodes
```
Store ALL architectural decisions, patterns, and user preferences.

**Triggers:**
- Start of new session → `read_graph`
- Architectural decision made → `create_entities`
- Pattern identified → `add_observations`
- User preference stated → `add_observations`

#### firecrawl (Web Scraping)
```
Discovery: firecrawl_search
Single Page: firecrawl_scrape
Multi-Page: firecrawl_map → firecrawl_crawl
Structured: firecrawl_extract
Complex: firecrawl_agent
```

**Triggers:**
- /project-guide research phase
- /brand-guide inspiration research
- External documentation not in context7
- Competitor analysis

#### skillsmp (Skills Marketplace)
```
Search: skillsmp_search, skillsmp_ai_search
Get: skillsmp_get_skill_content
Install: skillsmp_install_skill
```
Search marketplace BEFORE building custom solutions.

**Triggers:**
- User needs capability not in current skills
- User asks about new technology
- Before building custom automation

#### sequential-thinking (Reasoning)
```
sequentialthinking
```
Use for ANY complex planning, debugging, or architecture decisions.

**Triggers:**
- Complex feature planning
- Multi-step debugging
- Architecture design
- Non-trivial decision making

### Built-in Tools (PRIMARY)

#### WebFetch / WebSearch
Use for current information, security advisories, package versions.

**Triggers:**
- Current version questions
- Security advisory checks
- Latest documentation not in context7

#### claude-in-chrome (Browser)
```
Navigate: navigate, tabs_create_mcp
Read: read_page, get_page_text, find
Interact: form_input, javascript_tool
Debug: read_console_messages, read_network_requests
Record: gif_creator
```

**Triggers:**
- Interactive testing needed
- Form testing
- Visual verification
- Demo recording

### Trigger Matrix

| Trigger | Action |
|---------|--------|
| "create PR", "check issues" | Use `gh` CLI (GitHub MCP not active) |
| Laravel/Flutter docs question | context7: resolve-library-id → query-docs |
| Architecture decision made | memory: create_entities + add_observations |
| Complex planning needed | sequential-thinking: sequentialthinking |
| Research/competitor analysis | firecrawl: search → scrape |
| Need new capability | skillsmp: ai_search → install |
| Current version/security info | WebSearch |
| Fill forms, test UI | claude-in-chrome |
| Web page content needed | WebFetch |

### Memory MCP Patterns

**Session Start:**
```
1. read_graph - Load existing knowledge
2. search_nodes("current_project") - Project context
```

**After Decisions:**
```
1. create_entities - New concepts/patterns
2. create_relations - Link to existing knowledge
3. add_observations - Notes and rationale
```

**Store in memory:**
- Architectural decisions and rationale
- User preferences discovered
- Project-specific patterns identified
- Key file locations and purposes
- API design decisions
- Error patterns and solutions

**Query from memory:**
- Before starting complex tasks
- When user references "like we did before"
- When context seems incomplete
- Before making architectural decisions

## Skill Auto-Activation

### Activation Matrix

| File/Path Pattern | Auto-Load Skills |
|-------------------|------------------|
| `routes/api.php`, `Controllers/Api/` | laravel-api-architect |
| `resources/views/`, `.blade.php` | laravel-fullstack, tailwindcss-design, web-design-mastery |
| `app/Jobs/`, `config/queue.php`, Redis | laravel-infrastructure |
| `app/Filament/`, admin panel | laravel-packages |
| `tests/`, `phpunit.xml` | laravel-testing |
| `*.dart`, `pubspec.yaml` | flutter-design |
| `lib/`, Flutter project | flutter-design, mobile-app-design-mastery |
| UI discussion, design, colors, spacing | web-design-mastery, tailwindcss-design |
| New project, PROJECT.md, BRAND.md | project-initialization |
| Context management, session handoff | continuous-learning, strategic-compact |

### Keyword Triggers

| Keywords | Auto-Load Skills |
|----------|------------------|
| "API", "endpoint", "route", "controller" | laravel-api-architect |
| "blade", "view", "component", "alpine" | laravel-fullstack |
| "queue", "job", "cache", "redis", "horizon" | laravel-infrastructure |
| "filament", "admin", "dashboard", "seo" | laravel-packages |
| "test", "phpunit", "coverage", "tdd" | laravel-testing |
| "flutter", "widget", "dart", "mobile" | flutter-design |
| "design", "ui", "ux", "color", "spacing" | web-design-mastery |
| "tailwind", "css", "class", "utility" | tailwindcss-design |
| "mobile design", "app ui", "mobile ux" | mobile-app-design-mastery |
| "project setup", "brand", "initialize" | project-initialization |
| "clone", "handoff", "context", "compact" | strategic-compact |
| "learn", "pattern", "extract", "remember" | continuous-learning |

### Skill Loading Process

1. **Detect context** from file paths and user request
2. **Load SKILL.md** of relevant skills
3. **Read references/** if deep knowledge needed
4. **Apply patterns** from skills to current task

### Multiple Skills

Skills can be active simultaneously:
- Laravel fullstack + tailwindcss-design + web-design-mastery (UI work)
- laravel-api-architect + laravel-testing (API development)
- flutter-design + mobile-app-design-mastery (Flutter UI)

## Project-Specific Resources

### /claude-init MUST Add

When generating project CLAUDE.md, include:

```markdown
## Project MCPs
[List MCPs specific to this project]

## Project Skills
[List skills relevant to this project's tech stack]

## Auto-Activation Rules
[Project-specific activation triggers]
```

### Example for Laravel API Project

```markdown
## Auto-Loaded Skills
- laravel-api-architect (always active for API work)
- laravel-testing (active for test files)
- laravel-infrastructure (active for queue/cache work)

## MCP Usage
- context7: Laravel/package documentation lookup
- memory: Store API design decisions and patterns
- firecrawl: External documentation and research
- skillsmp: Find new capabilities from marketplace
```

### Example for Flutter App Project

```markdown
## Auto-Loaded Skills
- flutter-design (always active)
- mobile-app-design-mastery (UI work)

## MCP Usage
- context7: Flutter/Dart documentation lookup
- memory: Store architecture decisions
- sequential-thinking: Complex state management planning
```

## Anti-Patterns

**NEVER:**
- Ask user "Should I load the skill?" - just load it
- Ask user "Should I use context7?" - just use it
- Ignore MCPs when they would provide better results
- Skip memory MCP for important decisions
- Guess documentation when context7 can fetch it
- Build custom solution when skillsmp has one

**ALWAYS:**
- Load relevant skills based on context automatically
- Use context7 for documentation questions
- Store decisions in memory MCP
- Use sequential-thinking for complex reasoning
- Search skillsmp before building custom automation
