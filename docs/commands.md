# Command Reference

Complete reference for all available commands.

## Project Initialization Commands

### /project-guide

Create PROJECT.md through interactive wizard.

**Usage:**
```
/project-guide
```

**What it does:**
1. Asks about project name and type
2. Gathers target audience information
3. Defines problem and solution
4. Lists core features
5. Optionally researches competitors
6. Generates PROJECT.md

**Output:** `PROJECT.md` in project root

---

### /brand-guide

Create BRAND.md through interactive wizard.

**Usage:**
```
/brand-guide
```

**Prerequisites:**
- Reads PROJECT.md if exists

**What it does:**
1. Asks about brand personality
2. Defines color palette (HSL-based)
3. Sets typography scale
4. Establishes tone of voice
5. Creates spacing system
6. Optionally researches inspiration

**Output:** `BRAND.md` in project root

---

### /claude-init

Create project CLAUDE.md and configuration.

**Usage:**
```
/claude-init
```

**What it does:**
1. Detects tech stack from package files
2. Analyzes project structure
3. Reads PROJECT.md and BRAND.md
4. Asks about conventions
5. Generates customized CLAUDE.md
6. Creates .claude/settings.json

**Output:**
- `CLAUDE.md` in project root
- `.claude/settings.json` with hooks

---

## Workflow Commands

### /tdd

Start Test-Driven Development workflow.

**Usage:**
```
/tdd [feature description]
```

**Examples:**
```
/tdd user registration
/tdd order creation with validation
/tdd fix checkout total calculation
```

**What it does:**
1. Activates tdd-guide agent
2. Writes failing test first
3. Verifies test fails (RED)
4. Implements minimal code (GREEN)
5. Refactors while tests pass (REFACTOR)
6. Adds PHPDoc/DartDoc
7. Runs linter

**Constraints:**
- Never writes implementation before test
- Never skips failing test verification

---

### /plan

Create implementation plan for a feature.

**Usage:**
```
/plan [feature description]
```

**Examples:**
```
/plan payment integration with Stripe
/plan user role management system
/plan migrate orders to new schema
```

**What it does:**
1. Activates planner agent
2. Analyzes existing codebase
3. Identifies affected files
4. Designs solution aligned with patterns
5. Creates phased task breakdown
6. Identifies risks

**Output format:**
```markdown
# Implementation Plan: [Feature]

## Summary
## Prerequisites
## Phase 1: [Name]
### Tasks
### Verification
## Phase 2: [Name]
...
## Files to Create/Modify
## Risks
```

**Constraints:**
- Never includes time estimates
- Always references specific file paths

---

### /security-review

Run security audit on codebase.

**Usage:**
```
/security-review [scope]
```

**Examples:**
```
/security-review              # Full audit
/security-review app/Http     # Controllers only
/security-review before-deploy # Pre-deployment checklist
```

**What it does:**
1. Activates security-reviewer agent
2. Checks OWASP Top 10 vulnerabilities
3. Runs dependency audits
4. Reviews configuration
5. Produces actionable report

**Checks:**
- A01: Broken Access Control
- A02: Cryptographic Failures
- A03: Injection
- A04: Insecure Design
- A05: Security Misconfiguration
- A06: Vulnerable Components
- A07: Authentication Failures
- A08: Data Integrity Failures
- A09: Logging Failures
- A10: SSRF

**Output format:**
```markdown
## Security Audit Report

### Summary
### Critical Issues
### High Priority Issues
### Medium Priority Issues
### Passed Checks
### Recommendations
```

---

### /update-docs

Update code documentation.

**Usage:**
```
/update-docs [scope]
```

**Examples:**
```
/update-docs                    # Recent changes
/update-docs OrderService       # Specific class
/update-docs app/Services       # Directory
```

**What it does:**
1. Activates doc-updater agent
2. Analyzes git diff for changes
3. Generates PHPDoc or DartDoc
4. Updates OpenAPI if exists

**Scope:**
- Default: Files changed in last 5 commits
- Class name: Documents specific class
- Directory: Documents all classes in directory

**Constraints:**
- Never modifies README.md or CHANGELOG.md
- Always writes in English
- Follows existing documentation style

---

## Command Options

### Common Patterns

**Specific target:**
```
/command TargetName
```

**With context:**
```
/command for the order management module
```

**Scoped:**
```
/command app/Http/Controllers
```

---

## Agent Mapping

| Command | Primary Agent |
|---------|---------------|
| /project-guide | (interactive, no agent) |
| /brand-guide | (interactive, no agent) |
| /claude-init | (interactive, no agent) |
| /tdd | tdd-guide |
| /plan | planner |
| /security-review | security-reviewer |
| /update-docs | doc-updater |

---

## Best Practices

### 1. Use /plan for Complex Features
Before implementing multi-step features:
```
/plan [feature]
```

### 2. Always Use /tdd for New Code
Start with TDD workflow:
```
/tdd [feature]
```

### 3. Run /security-review Before Deploy
```
/security-review before-deploy
```

### 4. Update Docs After Major Changes
```
/update-docs
```

### 5. Initialize New Projects Properly
```
/project-guide
/brand-guide    # if UI project
/claude-init
```

---

## Context Management Commands

### /clone

Clone the current conversation for branching.

**Usage:**
```
/clone
```

**What it does:**
1. Gets current session ID and project path
2. Runs `clone-conversation.sh` script
3. Creates new conversation with all messages
4. Tags first message with `[CLONED <timestamp>]`
5. Updates history.jsonl

**After cloning:**
- Use `claude -r` to see conversations
- Look for `[CLONED Jan 7 14:30]` tag
- Original and clone both available

**Use case:** Try different approach without losing original thread.

---

### /half-clone

Clone only the later half of conversation to reduce context.

**Usage:**
```
/half-clone
```

**What it does:**
1. Gets current session ID
2. Counts clean user messages
3. Skips first half of conversation
4. Clones remaining half with new UUIDs
5. Tags with `[HALF-CLONE <timestamp>]`
6. Halves token counts in usage data

**After half-cloning:**
- Use `claude -r` to see conversations
- Look for `[HALF-CLONE Jan 7 14:30]` tag
- Recent work preserved, old context discarded

**Use case:** Long session with valuable recent work, need to free context.

---

### /handoff

Create HANDOFF.md for session handoff to fresh agent.

**Usage:**
```
/handoff
```

**What it does:**
1. Checks for existing HANDOFF.md
2. Reads existing if present
3. Creates/updates document with:
   - **Goal**: What we're trying to accomplish
   - **Current Progress**: What's been done
   - **What Worked**: Successful approaches
   - **What Didn't Work**: Failed approaches (avoid repeating)
   - **Next Steps**: Clear action items

**Output:** `HANDOFF.md` in project root

**Starting fresh with handoff:**
```
# Start new conversation
> path/to/HANDOFF.md
```

**Use case:** Clean context handoff while preserving critical information.

---

### /learn

Extract reusable patterns from session as skills.

**Usage:**
```
/learn
```

**What it does:**
1. Reviews current session
2. Identifies extractable patterns:
   - Error resolution patterns
   - Debugging techniques
   - Workarounds
   - Project-specific conventions
3. Drafts skill file
4. Asks for confirmation
5. Saves to `~/.claude/skills/learned/`

**Pattern file format:**
```markdown
# [Pattern Name]

**Extracted:** [Date]
**Context:** [When this applies]

## Problem
[What problem this solves]

## Solution
[The technique/workaround]

## Example
[Code example]

## When to Use
[Trigger conditions]
```

**What NOT to extract:**
- Simple typos
- One-time fixes
- External service issues

**Use case:** Build personal skill library from session learnings.

---

## Built-in Alternatives

### Native Claude Code Commands

| Built-in | Purpose |
|----------|---------|
| `/fork` | Fork session from within conversation |
| `/compact` | Summarize and free context |
| `--fork-session` | Fork with --resume or --continue |

**Tip:** Add to `~/.zshrc` for shorter `--fs` alias:
```bash
claude() {
  local args=()
  for arg in "$@"; do
    if [[ "$arg" == "--fs" ]]; then
      args+=("--fork-session")
    else
      args+=("$arg")
    fi
  done
  command claude "${args[@]}"
}
```

---

## Context Management Best Practices

### 1. Use /handoff for Clean Breaks
```
# Before stopping mid-feature
/handoff

# Next session
> HANDOFF.md
```

### 2. Use /half-clone for Long Sessions
```
# When context is filling up but recent work is valuable
/half-clone
```

### 3. Use /clone for Experimentation
```
# Before trying risky approach
/clone
# Then try the risky thing
```

### 4. Use /learn After Problem Solving
```
# After solving non-trivial issue
/learn
```

### 5. Monitor Context Usage
- Watch context bar in Claude Code
- Plan compaction at phase transitions
- Don't wait for auto-compact
