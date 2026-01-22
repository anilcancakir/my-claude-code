# Architecture Patterns

## Laravel: Service-Repository Pattern

### Layer Responsibilities
| Layer | Responsibility | Depends On |
|-------|---------------|------------|
| Controller | HTTP handling, validation delegation | Services, FormRequests |
| Service | Business logic, transactions, events | Repositories, Models |
| Repository | Complex queries, data access patterns | Models |
| Model | Data structure, relationships, scopes | Other Models |

### Controller (Thin)
Controllers should ONLY handle HTTP concerns:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreOrderRequest;
use App\Http\Resources\OrderResource;
use App\Services\OrderService;
use Illuminate\Http\JsonResponse;
use Symfony\Component\HttpFoundation\Response;

final class OrderController extends Controller
{
    public function __construct(
        private readonly OrderService $orderService,
    ) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->orderService->create($request->validated());

        return response()->json(
            new OrderResource($order),
            Response::HTTP_CREATED
        );
    }

    public function show(int $id): JsonResponse
    {
        $order = $this->orderService->findOrFail($id);

        $this->authorize('view', $order);

        return response()->json(new OrderResource($order));
    }
}
```

### Service (Business Logic)
Services contain ALL business logic:

```php
<?php

declare(strict_types=1);

namespace App\Services;

use App\Events\OrderCreated;
use App\Models\Order;
use App\Repositories\OrderRepository;
use Illuminate\Support\Facades\DB;

final class OrderService
{
    public function __construct(
        private readonly OrderRepository $orderRepository,
        private readonly InventoryService $inventoryService,
    ) {}

    /**
     * Create a new order with items.
     *
     * @param  array{customer_id: int, items: array}  $data
     * @return Order
     *
     * @throws \App\Exceptions\InsufficientInventoryException
     */
    public function create(array $data): Order
    {
        return DB::transaction(function () use ($data): Order {
            // Validate inventory
            $this->inventoryService->validateAvailability($data['items']);

            // Create order
            $order = $this->orderRepository->create([
                'customer_id' => $data['customer_id'],
                'status' => 'pending',
                'total' => $this->calculateTotal($data['items']),
            ]);

            // Attach items
            $this->orderRepository->attachItems($order, $data['items']);

            // Reserve inventory
            $this->inventoryService->reserve($order);

            // Dispatch event
            event(new OrderCreated($order));

            return $order;
        });
    }

    public function findOrFail(int $id): Order
    {
        return $this->orderRepository->findOrFail($id);
    }

    private function calculateTotal(array $items): float
    {
        // Business logic for calculation
    }
}
```

### Repository (Data Access)
Repositories handle complex queries:

```php
<?php

declare(strict_types=1);

namespace App\Repositories;

use App\Models\Order;
use Illuminate\Database\Eloquent\Collection;

final class OrderRepository
{
    /**
     * Create a new order.
     *
     * @param  array<string, mixed>  $data
     * @return Order
     */
    public function create(array $data): Order
    {
        return Order::query()->create($data);
    }

    public function findOrFail(int $id): Order
    {
        return Order::query()->findOrFail($id);
    }

    /**
     * Find orders by customer with optional status filter.
     */
    public function findByCustomer(int $customerId, ?string $status = null): Collection
    {
        return Order::query()
            ->where('customer_id', $customerId)
            ->when($status, fn ($query) => $query->where('status', $status))
            ->with(['items', 'customer'])
            ->orderByDesc('created_at')
            ->get();
    }

    /**
     * Attach items to an order.
     *
     * @param  array<int, array{product_id: int, quantity: int, price: float}>  $items
     */
    public function attachItems(Order $order, array $items): void
    {
        $order->items()->createMany($items);
    }
}
```

### Model (Data Structure)
Models define structure and relationships:

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

final class Order extends Model
{
    use HasFactory;

    protected $fillable = [
        'customer_id',
        'status',
        'total',
        'notes',
    ];

    protected $casts = [
        'total' => 'decimal:2',
    ];

    public function customer(): BelongsTo
    {
        return $this->belongsTo(Customer::class);
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    public function isPending(): bool
    {
        return $this->status === 'pending';
    }
}
```

## API Response Format

### Success Response
```json
{
    "success": true,
    "data": {
        "id": 1,
        "name": "Order #1001",
        "total": 150.00
    },
    "meta": {
        "timestamp": "2024-01-15T10:30:00Z"
    }
}
```

### Collection Response
```json
{
    "success": true,
    "data": [
        {"id": 1, "name": "Order #1001"},
        {"id": 2, "name": "Order #1002"}
    ],
    "meta": {
        "pagination": {
            "total": 50,
            "per_page": 15,
            "current_page": 1,
            "last_page": 4
        }
    }
}
```

### Error Response
```json
{
    "success": false,
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "The given data was invalid.",
        "details": {
            "email": ["The email field is required."]
        }
    }
}
```

### API Resource Implementation
```php
<?php

declare(strict_types=1);

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

final class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'status' => $this->status,
            'total' => $this->total,
            'customer' => new CustomerResource($this->whenLoaded('customer')),
            'items' => OrderItemResource::collection($this->whenLoaded('items')),
            'created_at' => $this->created_at->toISOString(),
        ];
    }
}
```

## Flutter Patterns

### Feature-First Structure
```
lib/
├── features/
│   ├── auth/
│   │   ├── data/
│   │   │   ├── datasources/
│   │   │   ├── models/
│   │   │   └── repositories/
│   │   ├── domain/
│   │   │   ├── entities/
│   │   │   ├── repositories/
│   │   │   └── usecases/
│   │   └── presentation/
│   │       ├── pages/
│   │       ├── widgets/
│   │       └── providers/
│   └── orders/
│       ├── data/
│       ├── domain/
│       └── presentation/
├── core/
│   ├── theme/
│   ├── widgets/
│   ├── utils/
│   └── network/
└── main.dart
```

### Repository Pattern (Flutter)
```dart
/// Repository interface (domain layer).
abstract class OrderRepository {
  Future<List<Order>> getAll();
  Future<Order> getById(String id);
  Future<Order> create(CreateOrderDto dto);
}

/// Repository implementation (data layer).
final class OrderRepositoryImpl implements OrderRepository {
  const OrderRepositoryImpl({required this.apiClient});

  final ApiClient apiClient;

  @override
  Future<List<Order>> getAll() async {
    final response = await apiClient.get('/orders');
    return (response.data as List)
        .map((json) => OrderModel.fromJson(json).toEntity())
        .toList();
  }
}
```

### Use Case Pattern
```dart
/// Single-purpose use case.
final class CreateOrderUseCase {
  const CreateOrderUseCase({required this.repository});

  final OrderRepository repository;

  Future<Order> call(CreateOrderDto dto) async {
    // Validate
    if (dto.items.isEmpty) {
      throw ArgumentError('Order must have at least one item');
    }

    // Execute
    return repository.create(dto);
  }
}
```

## Directory Structure Templates

### Laravel API Project
```
app/
├── Http/
│   ├── Controllers/
│   │   └── Api/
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
├── api.php
└── web.php
tests/
├── Feature/
└── Unit/
```

### Laravel Fullstack Project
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
└── Livewire/
resources/
├── views/
│   ├── components/
│   ├── layouts/
│   └── pages/
├── css/
└── js/
```
