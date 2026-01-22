# Coding Style Rules

These rules are ALWAYS enforced. No exceptions.

## Golden Rule: Language
- ALL code MUST be in English
- ALL comments MUST be in English
- ALL variable/function/class names MUST be in English
- ALL documentation (PHPDoc, DartDoc) MUST be in English

## PHP (Laravel)

### Standards
- PHP 8.4+ features: readonly, match, named arguments, property hooks
- ALWAYS use `declare(strict_types=1);` at file start
- ALWAYS use `final class` for Services, Controllers, Requests
- ALWAYS use type hints for parameters and return types
- ALWAYS use `readonly` for constructor-promoted properties

```php
<?php

declare(strict_types=1);

namespace App\Services;

final class OrderService
{
    public function __construct(
        private readonly OrderRepository $orderRepository,
    ) {}

    public function calculateTotal(array $items, float $taxRate): float
    {
        // ...
    }
}
```

### Documentation
- ALWAYS add PHPDoc for public methods
- ALWAYS add PHPDoc for complex private methods
- ALWAYS document exceptions thrown
- Use `@param`, `@return`, `@throws`, `@see`

```php
/**
 * Calculate the total order amount with tax.
 *
 * @param  array<int, OrderItem>  $items  Order items to calculate
 * @param  float  $taxRate  Tax rate as decimal (0.18 for 18%)
 * @return float Total amount including tax
 *
 * @throws \InvalidArgumentException When items array is empty
 */
public function calculateTotal(array $items, float $taxRate): float
```

### Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Class | PascalCase | `OrderService` |
| Method | camelCase | `calculateTotal` |
| Variable | camelCase | `$orderItems` |
| Constant | UPPER_SNAKE | `MAX_ITEMS` |
| Property | camelCase | `$isActive` |

### Anti-Patterns
- NEVER use `dd()`, `dump()`, `var_dump()` in production code
- NEVER use `any` type hint
- NEVER use dynamic properties
- NEVER use `@` error suppression
- NEVER use `eval()`

## Dart (Flutter)

### Standards
- Dart 3+ features: records, patterns, sealed classes
- ALWAYS use strict null safety
- ALWAYS prefer `const` constructors
- ALWAYS use `final` for immutable fields
- Use `late` sparingly and with caution

```dart
final class OrderService {
  const OrderService({required this.repository});

  final OrderRepository repository;

  double calculateTotal(List<OrderItem> items, {required double taxRate}) {
    // ...
  }
}
```

### Documentation
- ALWAYS add DartDoc for public classes
- ALWAYS add DartDoc for public methods
- ALWAYS document parameters with `[param]` syntax
- Include examples for complex APIs

```dart
/// Calculates the total order amount with tax.
///
/// [items] - The list of order items to calculate.
/// [taxRate] - Tax rate as decimal (0.18 for 18%).
///
/// Returns the total amount including tax.
///
/// Throws [ArgumentError] if items list is empty.
///
/// Example:
/// ```dart
/// final total = service.calculateTotal([item1, item2], taxRate: 0.18);
/// ```
double calculateTotal(List<OrderItem> items, {required double taxRate})
```

### Naming Conventions
| Type | Convention | Example |
|------|------------|---------|
| Class | PascalCase | `OrderService` |
| Method | camelCase | `calculateTotal` |
| Variable | camelCase | `orderItems` |
| Constant | lowerCamelCase | `maxItems` |
| Private | _prefix | `_internalValue` |

### Anti-Patterns
- NEVER use `print()` in production code
- NEVER ignore null safety
- NEVER use `dynamic` without good reason
- NEVER use `var` when type is unclear
- NEVER use mutable global state

## OOP Principles

### SOLID
- **Single Responsibility**: One class, one purpose
- **Open/Closed**: Open for extension, closed for modification
- **Liskov Substitution**: Subtypes must be substitutable
- **Interface Segregation**: Many small interfaces > one large
- **Dependency Inversion**: Depend on abstractions

### General Principles
- Immutability: NEVER mutate objects/arrays directly
- Composition over inheritance
- Dependency injection for testability
- Fail fast: validate early, throw early

### File Size Guidelines
- Typical: 200-400 lines
- Maximum: 800 lines
- If larger, consider splitting

### Class Organization
```php
final class OrderService
{
    // 1. Constants
    private const MAX_ITEMS = 100;

    // 2. Properties (readonly first)
    private readonly OrderRepository $orderRepository;

    // 3. Constructor
    public function __construct(OrderRepository $orderRepository) {}

    // 4. Public methods (most important first)
    public function create(array $data): Order {}
    public function update(Order $order, array $data): Order {}

    // 5. Protected methods
    protected function validate(array $data): void {}

    // 6. Private methods
    private function calculateTax(float $amount): float {}
}
```

## Linting (Mandatory)
- PHP: Pint runs automatically after every edit
- Dart: dart format runs automatically after every edit
- NEVER commit without passing lint
- NEVER disable lint rules without team discussion

## Comments
- Write self-documenting code
- Only add comments for complex logic
- PHPDoc/DartDoc for API documentation
- No emojis in code or comments
- No commented-out code (use git history)
