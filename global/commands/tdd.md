---
description: "Start Test-Driven Development workflow. Write failing test first, implement minimal code, refactor."
---

# /tdd Command

Activate TDD workflow for current task.

## What This Command Does
1. Activates the `tdd-guide` agent
2. Enforces RED → GREEN → REFACTOR cycle
3. Ensures tests are written before implementation

## Usage
```
/tdd [feature description]
```

## Examples
```
/tdd user registration
/tdd order creation with validation
/tdd fix checkout total calculation bug
```

## Workflow

### 1. Analyze Task
- Understand the feature/fix requirements
- Identify test scenarios (happy path + edge cases)
- Determine test type (Feature/Unit for Laravel, Unit/Widget for Flutter)

### 2. RED Phase - Write Failing Test
For Laravel:
```php
public function test_user_can_register_with_valid_data(): void
{
    $response = $this->postJson('/api/register', [
        'name' => 'John Doe',
        'email' => 'john@example.com',
        'password' => 'password123',
        'password_confirmation' => 'password123',
    ]);

    $response->assertStatus(201);
}
```

For Flutter:
```dart
test('calculates order total correctly', () {
  final calculator = OrderCalculator();
  expect(calculator.calculateTotal([Item(100)]), equals(100.0));
});
```

### 3. Run Test - Verify It Fails
```bash
# Laravel
php artisan test --filter=test_user_can_register_with_valid_data

# Flutter
flutter test test/unit/order_calculator_test.dart
```

### 4. GREEN Phase - Minimal Implementation
- Write ONLY enough code to make the test pass
- No extra features, no optimization
- Just make it work

### 5. Run Test - Verify It Passes
Same command as step 3

### 6. REFACTOR Phase
- Clean up code while keeping tests green
- Apply patterns (Service-Repository)
- Add PHPDoc/DartDoc
- Run linter (Pint/dart format)

### 7. Add More Tests
- Edge cases
- Error scenarios
- Validation failures

## Test Types

### Laravel
| Type | Location | Use For |
|------|----------|---------|
| Feature | tests/Feature/ | HTTP requests, full request lifecycle |
| Unit | tests/Unit/ | Isolated class testing, services |

### Flutter
| Type | Location | Use For |
|------|----------|---------|
| Unit | test/unit/ | Business logic, services, models |
| Widget | test/widget/ | UI components, user interactions |
| Integration | test/integration/ | Full app flows |

## Coverage Check
After implementation is complete:
```bash
# Laravel
php artisan test --coverage

# Flutter
flutter test --coverage
```

Target: 80% minimum, 100% for critical business logic

## Constraints
- NEVER write implementation before test
- NEVER skip the failing test verification
- ALWAYS run linter after code changes
- ALWAYS add PHPDoc/DartDoc to public methods
