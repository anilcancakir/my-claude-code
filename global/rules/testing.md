# Testing Rules

TDD is the DEFAULT workflow unless explicitly disabled in project CLAUDE.md.

## TDD Workflow

### RED → GREEN → REFACTOR
1. **RED**: Write a failing test that describes expected behavior
2. **GREEN**: Write minimal code to make the test pass
3. **REFACTOR**: Clean up while keeping tests green

### Test First, Always
- NEVER write implementation before tests
- NEVER skip the failing test phase
- NEVER consider feature complete without tests

## Coverage Requirements
| Scope | Minimum |
|-------|---------|
| Overall | 80% |
| Critical business logic | 100% |
| Edge cases | Must be tested |
| Error handling | Must be tested |

## Laravel Testing (PHPUnit)

### Test Types
| Type | Location | Use For |
|------|----------|---------|
| Feature | tests/Feature/ | HTTP requests, full request lifecycle |
| Unit | tests/Unit/ | Isolated class testing, services |

### Feature Test Template
```php
<?php

declare(strict_types=1);

namespace Tests\Feature;

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class OrderControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_creates_order_with_valid_data(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)
            ->postJson('/api/orders', [
                'items' => [
                    ['product_id' => 1, 'quantity' => 2],
                ],
            ]);

        $response->assertCreated()
            ->assertJsonStructure([
                'data' => ['id', 'total', 'status'],
            ]);

        $this->assertDatabaseHas('orders', [
            'user_id' => $user->id,
        ]);
    }

    public function test_returns_validation_error_for_empty_items(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)
            ->postJson('/api/orders', [
                'items' => [],
            ]);

        $response->assertUnprocessable()
            ->assertJsonValidationErrors(['items']);
    }

    public function test_requires_authentication(): void
    {
        $response = $this->postJson('/api/orders', []);

        $response->assertUnauthorized();
    }
}
```

### Unit Test Template
```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Services;

use App\Services\OrderService;
use PHPUnit\Framework\TestCase;

final class OrderServiceTest extends TestCase
{
    private OrderService $service;

    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new OrderService();
    }

    public function test_calculates_total_with_tax(): void
    {
        $items = [
            ['price' => 100, 'quantity' => 2],
        ];

        $total = $this->service->calculateTotal($items, taxRate: 0.18);

        $this->assertEquals(236.0, $total);
    }

    public function test_returns_zero_for_empty_items(): void
    {
        $total = $this->service->calculateTotal([], taxRate: 0.18);

        $this->assertEquals(0.0, $total);
    }

    public function test_throws_exception_for_negative_tax(): void
    {
        $this->expectException(\InvalidArgumentException::class);

        $this->service->calculateTotal([['price' => 100]], taxRate: -0.1);
    }
}
```

### PHPUnit Best Practices
- Use `test_` prefix for test methods
- Use `final class` for test classes
- Use descriptive names: `test_[action]_[expected_result]`
- Use `setUp()` for common initialization
- Use `RefreshDatabase` for database tests
- Use factories for model creation
- Group related tests in same class

## Flutter Testing

### Test Types
| Type | Location | Use For |
|------|----------|---------|
| Unit | test/unit/ | Business logic, services, models |
| Widget | test/widget/ | UI components, interactions |
| Integration | test/integration/ | Full app flows |

### Unit Test Template
```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('OrderCalculator', () {
    late OrderCalculator calculator;

    setUp(() {
      calculator = OrderCalculator();
    });

    test('calculates total with tax', () {
      final items = [
        OrderItem(price: 100, quantity: 2),
      ];

      final total = calculator.calculateTotal(items, taxRate: 0.18);

      expect(total, equals(236.0));
    });

    test('returns zero for empty items', () {
      final total = calculator.calculateTotal([], taxRate: 0.18);

      expect(total, equals(0.0));
    });

    test('throws ArgumentError for negative tax', () {
      expect(
        () => calculator.calculateTotal([OrderItem(price: 100)], taxRate: -0.1),
        throwsA(isA<ArgumentError>()),
      );
    });
  });
}
```

### Widget Test Template
```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('OrderButton', () {
    testWidgets('displays label', (tester) async {
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: OrderButton(
              label: 'Place Order',
              onPressed: () {},
            ),
          ),
        ),
      );

      expect(find.text('Place Order'), findsOneWidget);
    });

    testWidgets('calls onPressed when tapped', (tester) async {
      var pressed = false;

      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: OrderButton(
              label: 'Submit',
              onPressed: () => pressed = true,
            ),
          ),
        ),
      );

      await tester.tap(find.byType(OrderButton));
      await tester.pump();

      expect(pressed, isTrue);
    });

    testWidgets('shows loading indicator when loading', (tester) async {
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: OrderButton(
              label: 'Submit',
              isLoading: true,
              onPressed: () {},
            ),
          ),
        ),
      );

      expect(find.byType(CircularProgressIndicator), findsOneWidget);
    });
  });
}
```

### Flutter Testing Best Practices
- Use `group()` for related tests
- Use `setUp()` for common initialization
- Use `tester.pump()` after interactions
- Use `tester.pumpAndSettle()` for animations
- Use meaningful finder names

## Test Commands

### Laravel
```bash
# Run all tests
php artisan test

# Run specific test
php artisan test --filter=test_creates_order_with_valid_data

# Run with coverage
php artisan test --coverage

# Run specific file
php artisan test tests/Feature/OrderControllerTest.php
```

### Flutter
```bash
# Run all tests
flutter test

# Run specific file
flutter test test/unit/order_calculator_test.dart

# Run with coverage
flutter test --coverage

# Generate coverage report
genhtml coverage/lcov.info -o coverage/html
```

## Anti-Patterns
- NEVER skip tests "to save time"
- NEVER write tests after implementation (except for legacy code)
- NEVER have tests depend on external services
- NEVER ignore flaky tests
- NEVER use sleep() in tests (use proper async handling)
- NEVER test implementation details (test behavior)
