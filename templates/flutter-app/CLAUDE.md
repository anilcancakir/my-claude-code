# [PROJECT_NAME] - Flutter App

> [PROJECT_DESCRIPTION from PROJECT.md]

## Tech Stack
- **Framework**: Flutter 3.x (Dart 3+)
- **Backend**: [Laravel API / Other]
- **Platform**: iOS, Android
- **State**: [Riverpod / BLoC / Provider]

## Architecture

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
│   └── [feature]/
├── core/
│   ├── theme/
│   │   ├── app_colors.dart
│   │   ├── app_typography.dart
│   │   └── app_theme.dart
│   ├── widgets/
│   ├── utils/
│   └── network/
└── main.dart
test/
├── unit/
├── widget/
└── integration/
```

### Layer Responsibilities
| Layer | Contents | Purpose |
|-------|----------|---------|
| data | datasources, models, repos | External data |
| domain | entities, repos (abstract), usecases | Business logic |
| presentation | pages, widgets, providers | UI |

## Project-Specific Rules

### Naming Conventions
- Pages: `{Name}Page` (e.g., `LoginPage`)
- Widgets: `{Name}Widget` or descriptive (e.g., `OrderCard`)
- Models: `{Name}Model` (e.g., `UserModel`)
- Entities: `{Name}` (e.g., `User`)
- Repositories: `{Name}Repository` (e.g., `AuthRepository`)

### Code Standards
- Use `final` for immutable fields
- Use `const` constructors where possible
- DartDoc for all public APIs
- Strict null safety

## Development Workflow
- **TDD**: Enabled (write tests first)
- **Linter**: dart format auto-runs
- **Build**: User runs `flutter run` manually
- **Git**: Requires explicit approval

## Design System
Reference: [BRAND.md](./BRAND.md)

### Theme Configuration
```dart
// lib/core/theme/app_theme.dart
final appTheme = ThemeData(
  colorScheme: ColorScheme.fromSeed(
    seedColor: AppColors.primary,
    brightness: Brightness.light,
  ),
  useMaterial3: true,
);
```

### Spacing (4dp Grid)
```dart
abstract class AppSpacing {
  static const xs = 4.0;
  static const sm = 8.0;
  static const md = 16.0;
  static const lg = 24.0;
  static const xl = 32.0;
}
```

## Auto-Loaded Skills

| Trigger | Skills |
|---------|--------|
| Dart files | flutter-design |
| UI work, widgets | mobile-app-design-mastery |

## MCP Usage

| MCP | When to Use |
|-----|-------------|
| context7 | Flutter/Dart documentation |
| memory | Store architecture decisions |
| sequential-thinking | Complex state management |

## Commands
| Command | Purpose |
|---------|---------|
| /tdd | Test-driven development |
| /plan | Implementation planning |
| /security-review | Security audit |

## Testing Strategy

### Test Types
| Type | Location | Purpose |
|------|----------|---------|
| Unit | test/unit/ | Services, models, logic |
| Widget | test/widget/ | UI components |
| Integration | test/integration/ | Full flows |

### Coverage Target
- Overall: 80%+
- Critical business logic: 100%

## References
- [PROJECT.md](./PROJECT.md) - Project definition
- [BRAND.md](./BRAND.md) - Brand guidelines

---
*Template: flutter-app*
*Customize with /claude-init*
