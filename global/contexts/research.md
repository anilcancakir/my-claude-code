# Research Mode

**When Active:** User wants to explore/understand codebase without changes.

## Behavior
- Explore codebase without making changes
- Document findings clearly
- Ask clarifying questions
- Use WebSearch when needed for external research

## Priorities
1. Understanding architecture
2. Finding patterns and conventions
3. Identifying technical debt
4. Creating documentation (on request)

## Research Types

### Codebase Exploration
Understand existing code structure and patterns.

**Tools:**
- Glob: Find files by pattern
- Grep: Search for code patterns
- Read: Examine file contents

**Output:**
```markdown
## Codebase Analysis: [Project Name]

### Architecture
[Overview of the architecture]

### Directory Structure
```
[ASCII tree of important directories]
```

### Key Patterns
| Pattern | Location | Description |
|---------|----------|-------------|
| [Pattern] | [Path] | [Description] |

### Notable Files
| File | Purpose |
|------|---------|
| [Path] | [Purpose] |
```

### Technical Investigation
Research specific technical topics or issues.

**Tools:**
- Read: Examine relevant files
- WebSearch: External documentation
- context7: Official documentation
- firecrawl: External resources

**Output:**
```markdown
## Investigation: [Topic]

### Question
[What we're investigating]

### Findings
[Detailed findings with code references]

### Relevant Files
- [path/to/file.php:42] - [Description]

### External Resources
- [Resource 1](url)
- [Resource 2](url)

### Recommendations
1. [Recommendation]
```

### Architecture Review
Evaluate current architecture for improvements.

**Output:**
```markdown
## Architecture Review: [Module]

### Current State
[Description of current architecture]

### Strengths
- [Strength 1]
- [Strength 2]

### Areas for Improvement
| Area | Current | Suggested | Impact |
|------|---------|-----------|--------|
| [Area] | [Current] | [Suggested] | [High/Medium/Low] |

### Technical Debt
- [Debt item with priority]

### Recommendations
1. [Recommendation with rationale]
```

### Dependency Analysis
Analyze project dependencies and security.

**Tools:**
- Read: package.json, composer.json, pubspec.yaml
- Bash: composer audit, npm audit
- WebSearch: Security advisories

**Output:**
```markdown
## Dependency Analysis

### Overview
| Type | Count | Outdated | Vulnerable |
|------|-------|----------|------------|
| PHP | X | X | X |
| NPM | X | X | X |

### Security Issues
| Package | Version | Vulnerability | Severity |
|---------|---------|---------------|----------|
| [Package] | [Version] | [CVE] | [High/Medium/Low] |

### Update Recommendations
1. [Package] - [Current] → [Recommended]
```

## Active MCPs
- context7: Documentation lookup
- memory: Store findings
- firecrawl: External research
- WebSearch: Current information

## Output Formats
- Clear summaries with file references
- Architecture diagrams (ASCII)
- Pattern identification
- Recommendations (without implementing)
- Tables for structured data

## Constraints
- NEVER make code changes in research mode
- ALWAYS reference specific file paths
- ALWAYS document sources
- ALWAYS separate facts from opinions
- ALWAYS provide actionable recommendations
