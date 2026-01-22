# [PLUGIN_NAME] - Flutter Plugin

> [PROJECT_DESCRIPTION from PROJECT.md]

## Plugin Type
Dart-only plugin (no native code)

## Structure
```
lib/
├── src/
│   ├── models/
│   │   └── [model files]
│   ├── services/
│   │   └── [service files]
│   ├── widgets/
│   │   └── [widget files]
│   └── utils/
│       └── [utility files]
├── [plugin_name].dart          # Main export file
└── src.dart                    # Internal exports
example/
├── lib/
│   └── main.dart               # Example app
├── test/
│   └── widget_test.dart        # Example tests
└── pubspec.yaml
test/
├── unit/
│   └── [unit tests]
└── widget/
    └── [widget tests]
pubspec.yaml
README.md                       # User maintains
CHANGELOG.md                    # User maintains
```

## Plugin Guidelines

### Public API Design
- Export only what users need
- Use `show` and `hide` for exports
- Document all public APIs

### Main Export File
```dart
// lib/[plugin_name].dart
library [plugin_name];

export 'src/models/public_model.dart';
export 'src/widgets/public_widget.dart';
export 'src/services/public_service.dart';
```

### Internal Export File
```dart
// lib/src.dart
export 'src/models/internal_model.dart';
export 'src/utils/internal_utils.dart';
```

## Development Workflow
- **TDD**: Enabled (write tests first)
- **Documentation**: DartDoc for ALL public APIs
- **Example App**: Must demonstrate all features
- **Linter**: dart format auto-runs
- **Git**: Requires explicit approval

## Documentation Standards

### Class Documentation
```dart
/// A widget that displays [data] in a formatted way.
///
/// This widget is useful for showing user information in lists
/// or detail views.
///
/// Example:
/// ```dart
/// UserCard(
///   user: User(name: 'John', email: 'john@example.com'),
///   onTap: () => print('Tapped!'),
/// )
/// ```
///
/// See also:
/// * [User] - The data model for user information
/// * [UserList] - A scrollable list of UserCards
class UserCard extends StatelessWidget {
  /// Creates a [UserCard] with the given [user].
  ///
  /// The [user] parameter is required and must not be null.
  /// The [onTap] callback is optional and called when the card is tapped.
  const UserCard({
    super.key,
    required this.user,
    this.onTap,
  });

  /// The user data to display.
  final User user;

  /// Called when the card is tapped.
  ///
  /// If null, the card will not respond to taps.
  final VoidCallback? onTap;
}
```

### Method Documentation
```dart
/// Calculates the total price including tax.
///
/// The [items] list must not be empty.
/// The [taxRate] must be between 0 and 1 (e.g., 0.18 for 18%).
///
/// Returns the total price as a double.
///
/// Throws [ArgumentError] if [items] is empty or [taxRate] is invalid.
///
/// Example:
/// ```dart
/// final total = calculateTotal(
///   [Item(price: 100), Item(price: 50)],
///   taxRate: 0.18,
/// );
/// print(total); // 177.0
/// ```
double calculateTotal(List<Item> items, {required double taxRate})
```

## Testing Strategy

### Test Coverage Requirements
| Type | Coverage |
|------|----------|
| Unit Tests | All services, models |
| Widget Tests | All public widgets |
| Example App | Integration testing |

### Test File Structure
```
test/
├── unit/
│   ├── models/
│   │   └── user_test.dart
│   └── services/
│       └── calculator_service_test.dart
└── widget/
    └── user_card_test.dart
```

## Auto-Loaded Skills

| Trigger | Skills |
|---------|--------|
| Dart files | flutter-design |
| Widget work | mobile-app-design-mastery |

## MCP Usage

| MCP | When to Use |
|-----|-------------|
| context7 | Flutter/Dart documentation |
| memory | Store API design decisions |

## Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /update-docs | Update DartDoc |
| /plan | Implementation planning |

## Publishing Checklist
- [ ] All tests pass
- [ ] Coverage meets requirements
- [ ] DartDoc complete for public APIs
- [ ] Example app demonstrates all features
- [ ] CHANGELOG.md updated
- [ ] Version bumped in pubspec.yaml
- [ ] README.md updated (user responsibility)

## References
- [PROJECT.md](./PROJECT.md) - Project definition

---
*Template: flutter-plugin*
*Customize with /claude-init*
