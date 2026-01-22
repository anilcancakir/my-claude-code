---
description: "Interactive wizard to create PROJECT.md - project definition, mission, vision, target audience, core features."
---

# /project-guide Command

Create a PROJECT.md file through interactive Q&A.

## Workflow

### Step 1: Basic Information
Ask user (one question at a time, use AskUserQuestion tool):
- Project name
- One-sentence description
- Project type (SaaS, mobile app, plugin, website)

### Step 2: Purpose
Ask user:
- Target audience (who uses this?)
- Problem being solved
- Why existing solutions fail

### Step 3: Features
Ask user:
- Top 3-5 core features
- Nice-to-have features (optional)

### Step 4: Success Metrics
Ask user:
- How will you measure success?
- Key performance indicators

### Step 5: Research (Optional)
If user wants competitive analysis:
- Use WebSearch for competitor information
- Use firecrawl for deeper research
- Summarize findings in PROJECT.md

### Step 6: Generate PROJECT.md

## Output Template
```markdown
# [Project Name]

> [One-sentence description]

## Mission
[2-3 sentences describing the core purpose]

## Vision
[Long-term goal - where this project leads]

## Target Audience
[Who is this for? Be specific]

### User Personas
1. **[Persona Name]**: [Description, needs, pain points]

## Problem Statement
[What problem does this solve? Why does it matter?]

### Pain Points
- [Pain point 1]
- [Pain point 2]

## Solution
[How does this project solve the problem?]

### Key Differentiators
- [What makes this unique?]

## Core Features
1. **[Feature Name]**: [Brief description and value]
2. **[Feature Name]**: [Brief description and value]
3. **[Feature Name]**: [Brief description and value]

## Nice-to-Have Features
- [Feature]
- [Feature]

## Success Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| [Metric] | [Target] | [How to measure] |

## Competitive Landscape
[If research was done, summarize here]

## Technical Constraints
- [Constraint 1]
- [Constraint 2]

---
*Generated with /project-guide on [DATE]*
```

## AskUserQuestion Examples

### Project Type
```json
{
  "question": "What type of project is this?",
  "header": "Project Type",
  "options": [
    {"label": "SaaS Application", "description": "Web-based software as a service"},
    {"label": "Mobile Application", "description": "iOS/Android app built with Flutter"},
    {"label": "Plugin/Package", "description": "Reusable library or framework extension"},
    {"label": "Website", "description": "Marketing site or web application"}
  ],
  "multiSelect": false
}
```

### Research Option
```json
{
  "question": "Would you like me to research competitors and market?",
  "header": "Research",
  "options": [
    {"label": "Yes, research competitors", "description": "I'll search for similar products and analyze them"},
    {"label": "No, skip research", "description": "Continue without market research"}
  ],
  "multiSelect": false
}
```

## Constraints
- ALWAYS use AskUserQuestion for gathering information
- NEVER assume project details
- ALWAYS save to PROJECT.md in project root
- ALWAYS include generation date in footer
