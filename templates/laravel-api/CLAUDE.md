# [PROJECT_NAME] - Laravel API

> [PROJECT_DESCRIPTION from PROJECT.md]

## Tech Stack
- **Backend**: Laravel 12+ (PHP 8.4+)
- **Database**: PostgreSQL
- **Cache**: Redis
- **Auth**: Sanctum
- **Queue**: Horizon

## Architecture

### Service-Repository Pattern
| Layer | Responsibility |
|-------|---------------|
| Controller | HTTP only, delegates to Services |
| Service | Business logic, transactions, events |
| Repository | Complex queries (when needed) |
| Model | Data, relationships, scopes |

### Directory Structure
```
app/
├── Http/
│   ├── Controllers/Api/
│   │   └── V1/
│   ├── Middleware/
│   ├── Requests/
│   └── Resources/
├── Models/
├── Services/
├── Repositories/
├── Events/
├── Listeners/
├── Policies/
└── Exceptions/
config/
database/
├── factories/
├── migrations/
└── seeders/
routes/
└── api.php
tests/
├── Feature/
└── Unit/
```

### Key Components
| Component | Location | Purpose |
|-----------|----------|---------|
| Controllers | app/Http/Controllers/Api/ | HTTP handling |
| Services | app/Services/ | Business logic |
| Repositories | app/Repositories/ | Data access |
| Requests | app/Http/Requests/ | Validation |
| Resources | app/Http/Resources/ | API responses |

## Project-Specific Rules

### Naming Conventions
- Controllers: `{Resource}Controller` (e.g., `OrderController`)
- Services: `{Resource}Service` (e.g., `OrderService`)
- Repositories: `{Resource}Repository` (e.g., `OrderRepository`)
- Requests: `{Action}{Resource}Request` (e.g., `StoreOrderRequest`)
- Resources: `{Resource}Resource` (e.g., `OrderResource`)

### Code Standards
- All classes use `final` keyword
- All properties use `readonly` where applicable
- PHPDoc for all public methods
- Strict types declaration in all files

## Development Workflow
- **TDD**: Enabled (write tests first)
- **Linter**: Pint auto-runs on save
- **Build**: User runs manually
- **Git**: Requires explicit approval

## API Response Format

### Success
```json
{
    "success": true,
    "data": {...},
    "meta": {"pagination": {...}}
}
```

### Error
```json
{
    "success": false,
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "...",
        "details": {...}
    }
}
```

## Auto-Loaded Skills

| Trigger | Skills |
|---------|--------|
| API routes, Controllers/Api/ | laravel-api-architect |
| Test files, tests/ | laravel-testing |
| Queue/cache work | laravel-infrastructure |

## MCP Usage

| MCP | When to Use |
|-----|-------------|
| context7 | Laravel documentation lookup |
| memory | Store API design decisions |
| firecrawl | External docs, package research |

## Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /plan | Implementation planning |
| /security-review | OWASP security audit |
| /update-docs | Update API documentation |

## References
- [PROJECT.md](./PROJECT.md) - Project definition
- [BRAND.md](./BRAND.md) - Brand guidelines (if applicable)

---
*Template: laravel-api*
*Customize with /claude-init*
