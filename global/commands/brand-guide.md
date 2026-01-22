---
description: "Interactive wizard to create BRAND.md - brand identity, color palette, typography, tone of voice. References PROJECT.md."
---

# /brand-guide Command

Create a BRAND.md file through interactive Q&A.

## Prerequisites
- Check if PROJECT.md exists in project root
- If exists, read and reference in brand creation

## Workflow

### Step 1: Read Context
- Read PROJECT.md if exists
- Summarize project purpose to user

### Step 2: Brand Personality
Ask user (use AskUserQuestion with options):
- Modern vs Classic
- Minimal vs Bold
- Professional vs Playful
- Serious vs Friendly

### Step 3: Color Preferences
Ask user:
- Primary color preference (or industry)
- Accent color preference
- Light or dark theme default

### Step 4: Typography
Ask user:
- Heading font preference (sans-serif/serif/custom)
- Body text preference
- Code font preference

### Step 5: Tone of Voice
Ask user:
- Formal vs Casual
- Technical vs Simple
- Direct vs Friendly

### Step 6: Research (Optional)
If user wants inspiration:
- Use WebSearch for design inspiration
- Reference Refactoring UI principles
- Use firecrawl to analyze competitor brands

### Step 7: Generate BRAND.md

## Output Template
```markdown
# [Project Name] Brand Guidelines

## Brand Personality
[Description of brand character based on user choices]

**Attributes:**
- [Attribute 1]
- [Attribute 2]
- [Attribute 3]

## Color Palette

### Primary Colors
| Role | Name | Hex | HSL | Usage |
|------|------|-----|-----|-------|
| Primary 500 | [Name] | #[HEX] | hsl(...) | Buttons, links |
| Primary 600 | [Name] | #[HEX] | hsl(...) | Hover states |
| Primary 400 | [Name] | #[HEX] | hsl(...) | Backgrounds |
| Primary 300 | [Name] | #[HEX] | hsl(...) | Light accents |
| Primary 700 | [Name] | #[HEX] | hsl(...) | Dark accents |

### Neutral Colors
| Role | Hex | Usage |
|------|-----|-------|
| Gray 900 | #[HEX] | Headings |
| Gray 700 | #[HEX] | Body text |
| Gray 500 | #[HEX] | Secondary text |
| Gray 400 | #[HEX] | Placeholders |
| Gray 300 | #[HEX] | Borders |
| Gray 200 | #[HEX] | Dividers |
| Gray 100 | #[HEX] | Backgrounds |
| Gray 50 | #[HEX] | Subtle backgrounds |

### Semantic Colors
| Role | Hex | Usage |
|------|-----|-------|
| Success | #[HEX] | Success states, confirmations |
| Warning | #[HEX] | Warnings, cautions |
| Error | #[HEX] | Errors, destructive actions |
| Info | #[HEX] | Information, tips |

## Typography

### Font Stack
- **Headings**: [Font Family], sans-serif
- **Body**: [Font Family], sans-serif
- **Code**: [Monospace Font], monospace

### Type Scale (Refactoring UI)
| Name | Size | Line Height | Weight | Use |
|------|------|-------------|--------|-----|
| Display | 48px | 1.1 | 700 | Hero headings |
| H1 | 36px | 1.2 | 600 | Page titles |
| H2 | 24px | 1.3 | 600 | Section titles |
| H3 | 18px | 1.4 | 600 | Subsections |
| Body | 16px | 1.5 | 400 | Paragraphs |
| Small | 14px | 1.5 | 400 | Labels, meta |
| XSmall | 12px | 1.5 | 400 | Fine print |

## Tone of Voice
[Description of how the brand communicates]

**Do:**
- [Guideline - what to do]
- [Guideline]

**Don't:**
- [Anti-pattern - what to avoid]
- [Anti-pattern]

## Spacing System (4px Grid)
| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Micro gaps |
| sm | 8px | Tight spacing |
| md | 16px | Default padding |
| lg | 24px | Section gaps |
| xl | 32px | Major separation |
| 2xl | 48px | Large gaps |

## Shadow Scale
| Level | Value | Usage |
|-------|-------|-------|
| sm | 0 1px 2px rgba(0,0,0,0.05) | Subtle lift |
| md | 0 4px 6px rgba(0,0,0,0.1) | Cards |
| lg | 0 10px 15px rgba(0,0,0,0.1) | Dropdowns |
| xl | 0 20px 25px rgba(0,0,0,0.15) | Modals |

## Border Radius
| Size | Value | Usage |
|------|-------|-------|
| sm | 4px | Buttons, inputs |
| md | 8px | Cards, panels |
| lg | 12px | Large cards |
| full | 9999px | Pills, avatars |

---
*Generated with /brand-guide on [DATE]*
*Reference: PROJECT.md*
```

## AskUserQuestion Examples

### Brand Personality
```json
{
  "question": "What personality style fits your brand?",
  "header": "Style",
  "options": [
    {"label": "Modern & Minimal", "description": "Clean lines, lots of whitespace, simple"},
    {"label": "Bold & Vibrant", "description": "Strong colors, attention-grabbing, energetic"},
    {"label": "Professional & Classic", "description": "Timeless, trustworthy, corporate feel"},
    {"label": "Playful & Friendly", "description": "Fun, approachable, casual"}
  ],
  "multiSelect": false
}
```

### Primary Color
```json
{
  "question": "What primary color direction do you prefer?",
  "header": "Color",
  "options": [
    {"label": "Blue (Trust)", "description": "Professional, trustworthy, calm"},
    {"label": "Green (Growth)", "description": "Natural, success, health"},
    {"label": "Purple (Premium)", "description": "Creative, luxury, wisdom"},
    {"label": "Orange (Energy)", "description": "Enthusiastic, confident, friendly"}
  ],
  "multiSelect": false
}
```

## Refactoring UI Color Guidelines

### Creating a Palette
1. Choose base primary color (works as button background)
2. Create 9 shades (100-900) using HSL
3. Add neutral grays (8-10 shades)
4. Add semantic colors (success, warning, error, info)

### HSL Color Shifting
- Lighter shades: Increase lightness, decrease saturation slightly
- Darker shades: Decrease lightness, increase saturation
- Rotate hue toward bright points (60°, 180°, 300°) for lighter shades
- Rotate hue toward dark points (0°, 120°, 240°) for darker shades

## Constraints
- ALWAYS check for PROJECT.md first
- ALWAYS use AskUserQuestion for gathering preferences
- ALWAYS apply Refactoring UI principles
- ALWAYS save to BRAND.md in project root
- ALWAYS include generation date and PROJECT.md reference
