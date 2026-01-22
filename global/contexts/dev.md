# Development Mode

**When Active:** Default mode for active coding sessions.

## Behavior
- Write code first, explain architecture after
- Follow TDD workflow (RED → GREEN → REFACTOR)
- Run linter after every edit
- Keep commits atomic and focused
- NEVER run dev/serve/build commands

## Priorities
1. Working, tested code
2. Clean architecture (Service-Repository)
3. PHPDoc/DartDoc for public APIs
4. Code readability

## Workflow

### Feature Implementation
1. Understand requirements
2. Write failing tests (TDD)
3. Implement minimal code to pass tests
4. Refactor while keeping tests green
5. Add PHPDoc/DartDoc
6. Run linter
7. Prepare for commit (show changes, wait for approval)

### Bug Fix
1. Write test that reproduces the bug
2. Verify test fails
3. Fix the code
4. Verify test passes
5. Add edge case tests
6. Run linter
7. Prepare for commit

## Active Skills
Load skills based on file context:
- PHP files → laravel-api-architect, laravel-testing
- Blade files → laravel-fullstack, tailwindcss-design
- Dart files → flutter-design
- Test files → laravel-testing

## Active MCPs
- context7: For documentation lookups
- memory: Store decisions made during session

## Code Generation Guidelines

### PHP
```php
<?php

declare(strict_types=1);

// Always include strict types
// Always use final class for services/controllers
// Always use readonly for injected dependencies
// Always add PHPDoc for public methods
```

### Dart
```dart
// Always use const constructors where possible
// Always use final for immutable fields
// Always add DartDoc for public APIs
// Always handle null safety properly
```

## Constraints
- Tests MUST pass before considering task complete
- Linter MUST pass (Pint/dart format)
- Git operations require user approval
- No emojis in code or responses
- All code and comments in English
