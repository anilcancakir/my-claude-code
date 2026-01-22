# Setup Guide

Complete installation guide for my-claude-code.

## Prerequisites

- **Claude Code CLI** installed and configured
- **Node.js 18+** (for MCP servers)
- **PHP 8.4+** with Composer (for Laravel projects)
- **Flutter 3.x** with Dart 3+ (for Flutter projects)

## Quick Install

```bash
# Clone the repository
git clone https://github.com/anilcancakir/my-claude-code.git
cd my-claude-code

# Backup and install
[ -d ~/.claude ] && mv ~/.claude ~/.claude.backup.$(date +%Y%m%d)
cp -r global/* ~/.claude/
cp -r global/scripts ~/.claude/

# Optional: Configure MCP servers
cp mcp-config/claude.json ~/.claude.json
```

## Detailed Installation

### Step 1: Clone Repository

```bash
git clone https://github.com/anilcancakir/my-claude-code.git
cd my-claude-code
```

### Step 2: Backup Existing Config

```bash
# Backup existing ~/.claude if it exists
[ -d ~/.claude ] && mv ~/.claude ~/.claude.backup.$(date +%Y%m%d)

# Backup existing MCP config if it exists
[ -f ~/.claude.json ] && mv ~/.claude.json ~/.claude.json.backup.$(date +%Y%m%d)
```

### Step 3: Install Global Configuration

```bash
# Create ~/.claude directory
mkdir -p ~/.claude

# Copy all configuration
cp global/CLAUDE.md ~/.claude/
cp global/settings.json ~/.claude/

# Copy components
cp -r global/agents ~/.claude/
cp -r global/commands ~/.claude/
cp -r global/rules ~/.claude/
cp -r global/contexts ~/.claude/
cp -r global/skills ~/.claude/
cp -r global/scripts ~/.claude/
```

### Step 4: Configure MCP Servers (Optional)

```bash
# Copy MCP configuration
cp mcp-config/claude.json ~/.claude.json

# Set environment variables (add to ~/.zshrc or ~/.bashrc)
echo 'export FIRECRAWL_API_KEY="your_firecrawl_key"' >> ~/.zshrc
source ~/.zshrc
```

### Step 5: Verify Installation

```bash
# Check files exist
ls -la ~/.claude/
ls ~/.claude/agents/     # Should show 4 agents
ls ~/.claude/commands/   # Should show 11 commands
ls ~/.claude/skills/     # Should show 12 skills
ls ~/.claude/rules/      # Should show 7 rules

# Start Claude Code
cd /path/to/your/project
claude

# Test commands
# Type: /help
```

## Using Templates

Templates provide pre-configured CLAUDE.md for different project types.

### Laravel API Project

```bash
cd /path/to/your/laravel-project

# Copy from cloned repo
cp ~/my-claude-code/templates/laravel-api/CLAUDE.md .
cp -r ~/my-claude-code/templates/laravel-api/.claude .

# Or if repo is elsewhere
cp /path/to/my-claude-code/templates/laravel-api/CLAUDE.md .
cp -r /path/to/my-claude-code/templates/laravel-api/.claude .

# Customize with interactive wizard
claude
# Then run: /claude-init
```

### Laravel Fullstack Project

```bash
cd /path/to/your/laravel-project

cp /path/to/my-claude-code/templates/laravel-fullstack/CLAUDE.md .
cp -r /path/to/my-claude-code/templates/laravel-fullstack/.claude .
```

### Flutter App Project

```bash
cd /path/to/your/flutter-project

cp /path/to/my-claude-code/templates/flutter-app/CLAUDE.md .
cp -r /path/to/my-claude-code/templates/flutter-app/.claude .
```

### Flutter Plugin Project

```bash
cd /path/to/your/flutter-plugin

cp /path/to/my-claude-code/templates/flutter-plugin/CLAUDE.md .
cp -r /path/to/my-claude-code/templates/flutter-plugin/.claude .
```

## Project Initialization Workflow

### 1. Create PROJECT.md (Optional but Recommended)

```bash
claude
# Then run:
/project-guide
```

This interactive wizard will:
- Ask about project name, type, audience
- Define problem and solution
- List core features
- Optionally research competitors

### 2. Create BRAND.md (For UI Projects)

```bash
/brand-guide
```

This wizard will:
- Read PROJECT.md for context
- Ask about brand personality
- Define color palette (Refactoring UI principles)
- Set typography scale
- Establish tone of voice

### 3. Initialize CLAUDE.md

```bash
/claude-init
```

This will:
- Detect tech stack from package files
- Read PROJECT.md and BRAND.md
- Ask about conventions
- Generate customized CLAUDE.md
- Create .claude/settings.json with hooks

## Directory Structure After Setup

### Global (~/.claude/)

```
~/.claude/
├── CLAUDE.md                    # User-level config
├── settings.json                # Global hooks
├── agents/                      # 4 specialized agents
│   ├── planner.md              # Implementation planning (Opus)
│   ├── tdd-guide.md            # TDD workflow (Sonnet)
│   ├── security-reviewer.md    # Security audit (Opus)
│   └── doc-updater.md          # Documentation (Haiku)
├── commands/                    # 11 slash commands
│   ├── project-guide.md        # Create PROJECT.md
│   ├── brand-guide.md          # Create BRAND.md
│   ├── claude-init.md          # Initialize project config
│   ├── tdd.md                  # TDD workflow
│   ├── plan.md                 # Implementation planning
│   ├── security-review.md      # Security audit
│   ├── update-docs.md          # Update documentation
│   ├── clone.md                # Clone conversation
│   ├── half-clone.md           # Clone later half
│   ├── handoff.md              # Create handoff document
│   └── learn.md                # Extract patterns
├── rules/                       # 7 rule files
│   ├── security.md             # OWASP + Laravel security
│   ├── coding-style.md         # PHP 8.4+, Dart 3+, OOP
│   ├── testing.md              # TDD default, 80% coverage
│   ├── git-workflow.md         # Conventional commits
│   ├── patterns.md             # Service-Repository, API format
│   ├── auto-resources.md       # MCP/Skill auto-activation
│   └── model-selection.md      # Task-based model guide
├── contexts/                    # 3 context modes
│   ├── dev.md                  # Development mode
│   ├── review.md               # Code review mode
│   └── research.md             # Research mode
├── scripts/                     # Helper scripts
│   ├── clone-conversation.sh   # Full conversation clone
│   └── half-clone-conversation.sh  # Later half clone
└── skills/                      # 12 domain skills
    ├── laravel-api-architect/
    ├── laravel-fullstack/
    ├── laravel-infrastructure/
    ├── laravel-packages/
    ├── laravel-testing/
    ├── flutter-design/
    ├── web-design-mastery/
    ├── tailwindcss-design/
    ├── mobile-app-design-mastery/
    ├── project-initialization/
    ├── continuous-learning/
    ├── strategic-compact/
    └── learned/                 # User-extracted patterns
```

### Project Directory

```
your-project/
├── CLAUDE.md                    # Project-specific config
├── PROJECT.md                   # Project definition
├── BRAND.md                     # Brand guidelines
└── .claude/
    └── settings.json            # Project-specific hooks
```

## Model Selection Reference

Choose the right model for your task:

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

## Troubleshooting

### Hooks Not Working

1. Check `~/.claude/settings.json` syntax:
   ```bash
   cat ~/.claude/settings.json | python -m json.tool
   ```

2. Ensure Pint is installed (Laravel):
   ```bash
   composer require laravel/pint --dev
   ```

3. Ensure dart is in PATH (Flutter):
   ```bash
   which dart
   ```

### MCP Servers Not Loading

1. Check `~/.claude.json` syntax:
   ```bash
   cat ~/.claude.json | python -m json.tool
   ```

2. Verify environment variables:
   ```bash
   echo $FIRECRAWL_API_KEY
   ```

3. Test MCP server manually:
   ```bash
   npx -y @modelcontextprotocol/server-memory
   ```

### Commands Not Showing

1. Verify files are in correct location:
   ```bash
   ls ~/.claude/commands/
   ```

2. Check frontmatter syntax:
   ```bash
   head -5 ~/.claude/commands/tdd.md
   ```

### Skills Not Loading

1. Verify skill structure:
   ```bash
   ls ~/.claude/skills/laravel-api-architect/
   # Should contain: SKILL.md, references/
   ```

2. Check SKILL.md frontmatter:
   ```bash
   head -20 ~/.claude/skills/laravel-api-architect/SKILL.md
   ```

### Clone Scripts Not Working

1. Make scripts executable:
   ```bash
   chmod +x ~/.claude/scripts/*.sh
   ```

2. Check bash is available:
   ```bash
   which bash
   ```

## Updating

To update the configuration:

```bash
cd /path/to/my-claude-code
git pull

# Re-copy updated files (preserves learned/ skills)
cp global/CLAUDE.md ~/.claude/
cp global/settings.json ~/.claude/
cp -r global/agents ~/.claude/
cp -r global/commands ~/.claude/
cp -r global/rules ~/.claude/
cp -r global/contexts ~/.claude/
cp -r global/scripts ~/.claude/

# Update skills (preserving learned/)
for skill in global/skills/*/; do
  skill_name=$(basename "$skill")
  if [ "$skill_name" != "learned" ]; then
    cp -r "$skill" ~/.claude/skills/
  fi
done
```

## Uninstall

To remove the configuration:

```bash
# Remove global config
rm -rf ~/.claude
rm -f ~/.claude.json

# Restore backup if exists
[ -d ~/.claude.backup.* ] && mv ~/.claude.backup.* ~/.claude
```

## Customization

### Modify for Your Stack

Edit `~/.claude/CLAUDE.md` to adjust:
- Tech stack preferences
- Response style
- MCP server usage
- Skill activation rules

### Add Custom Skills

Create new skills in `~/.claude/skills/your-skill/`:

```
your-skill/
├── SKILL.md           # Skill definition with frontmatter
└── references/        # Deep knowledge files
    └── topic.md
```

### Add Custom Commands

Create command in `~/.claude/commands/your-command.md`:

```yaml
---
description: "Brief description for /help"
---

# Command instructions here
```

### Extract Patterns from Sessions

Use `/learn` to extract reusable patterns:

```bash
/learn
```

This saves patterns to `~/.claude/skills/learned/` for future sessions.
