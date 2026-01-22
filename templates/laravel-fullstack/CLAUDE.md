# [PROJECT_NAME] - Laravel Fullstack

> [PROJECT_DESCRIPTION from PROJECT.md]

## Tech Stack
- **Backend**: Laravel 12+ (PHP 8.4+)
- **Frontend**: Blade + Alpine.js + TailwindCSS v4
- **Database**: PostgreSQL
- **Cache**: Redis
- **Build**: Vite

## Architecture

### Backend (Service-Repository Pattern)
| Layer | Responsibility |
|-------|---------------|
| Controller | HTTP handling, view rendering |
| Service | Business logic |
| Repository | Complex queries |
| Model | Data, relationships |

### Frontend
- Blade components (anonymous preferred)
- Alpine.js for interactivity
- TailwindCSS v4 with theme variables
- Vite for asset compilation

### Directory Structure
```
app/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   └── Requests/
├── Models/
├── Services/
├── View/
│   └── Components/
└── Livewire/ (optional)
resources/
├── views/
│   ├── components/
│   │   ├── layouts/
│   │   ├── ui/
│   │   └── forms/
│   ├── layouts/
│   └── pages/
├── css/
│   └── app.css
└── js/
    └── app.js
```

### Key Components
| Component | Location | Purpose |
|-----------|----------|---------|
| Controllers | app/Http/Controllers/ | HTTP + Views |
| Blade Components | resources/views/components/ | Reusable UI |
| Layouts | resources/views/layouts/ | Page templates |
| Pages | resources/views/pages/ | Page views |

## Project-Specific Rules

### Blade Component Conventions
- Use anonymous components where possible
- Props with `@props(['prop' => 'default'])`
- Slots for content projection
- x-data for Alpine.js state

### Alpine.js Patterns
```html
<div x-data="{ open: false }">
    <button @click="open = !open">Toggle</button>
    <div x-show="open" x-transition>Content</div>
</div>
```

### TailwindCSS Guidelines
- Use design tokens from BRAND.md
- 4px spacing grid
- Component-specific styles in Blade files
- Global styles in app.css

## Development Workflow
- **TDD**: Enabled (write tests first)
- **Linter**: Pint auto-runs on save
- **Build**: User runs `npm run dev` manually
- **Git**: Requires explicit approval

## Design System
Reference: [BRAND.md](./BRAND.md)

- **Spacing**: 4px grid (4, 8, 12, 16, 24, 32, 48, 64)
- **Colors**: HSL-based palette from BRAND.md
- **Typography**: Type scale from Refactoring UI
- **Shadows**: Elevation scale (sm, md, lg, xl)

## Auto-Loaded Skills

| Trigger | Skills |
|---------|--------|
| Blade files, views/ | laravel-fullstack, web-design-mastery |
| TailwindCSS, styling | tailwindcss-design |
| API routes | laravel-api-architect |
| Test files | laravel-testing |

## MCP Usage

| MCP | When to Use |
|-----|-------------|
| context7 | Laravel, Alpine, Tailwind docs |
| memory | Store design decisions |
| firecrawl | Design inspiration research |

## Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /plan | Implementation planning |
| /security-review | OWASP security audit |

## References
- [PROJECT.md](./PROJECT.md) - Project definition
- [BRAND.md](./BRAND.md) - Brand guidelines

---
*Template: laravel-fullstack*
*Customize with /claude-init*
