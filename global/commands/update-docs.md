---
description: "Update API documentation, PHPDoc, and DartDoc. Analyzes recent changes and generates documentation."
---

# /update-docs Command

Update code documentation based on recent changes.

## What This Command Does
1. Activates the `doc-updater` agent
2. Analyzes git diff for changed files
3. Generates/updates PHPDoc or DartDoc
4. Updates OpenAPI specification if exists

## Usage
```
/update-docs [scope]
```

## Examples
```
/update-docs                        # Document recent changes
/update-docs OrderService           # Document specific class
/update-docs app/Http/Controllers   # Document directory
/update-docs --api                  # Update OpenAPI only
```

## Workflow

### 1. Identify Changes
```bash
# Get recently changed files
git diff --name-only HEAD~5

# Or specific files
git diff --name-only main..HEAD
```

### 2. Analyze Each File
- Read file content
- Identify public classes and methods
- Check existing documentation
- Determine what needs updating

### 3. Generate Documentation

#### PHPDoc (Laravel)
For each public method:
```php
/**
 * [Brief description].
 *
 * [Extended description if needed]
 *
 * @param  Type  $param  [Description]
 * @return Type [Description]
 *
 * @throws Exception [When this happens]
 */
```

#### DartDoc (Flutter)
For each public method:
```dart
/// [Brief description].
///
/// [Extended description if needed]
///
/// [param] - [Description]
///
/// Returns [description].
///
/// Throws [Exception] when [condition].
```

### 4. Update OpenAPI (if exists)
For API controllers, update:
- Endpoint documentation
- Request/response schemas
- Authentication requirements

## Documentation Standards

### PHPDoc Required Elements
| Element | When Required |
|---------|---------------|
| @param | All parameters |
| @return | Non-void methods |
| @throws | Methods that throw |
| @see | Related classes |

### DartDoc Required Elements
| Element | When Required |
|---------|---------------|
| /// summary | All public members |
| [param] | All parameters |
| Returns | Non-void methods |
| Throws | Methods that throw |
| Example | Complex APIs |

## Output Format

```markdown
## Documentation Update Report

### Files Updated
| File | Changes |
|------|---------|
| `app/Services/OrderService.php` | Added PHPDoc to 3 methods |
| `app/Http/Controllers/OrderController.php` | Added OpenAPI annotations |

### PHPDoc Added

#### OrderService.php
```php
/**
 * Calculate the total order amount including tax.
 *
 * @param  array<int, OrderItem>  $items
 * @param  float  $taxRate
 * @return float
 *
 * @throws \InvalidArgumentException
 */
public function calculateTotal(array $items, float $taxRate): float
```

### OpenAPI Updated
- POST /api/orders - Added request body schema
- GET /api/orders/{id} - Added response schema

### Skipped (No Public API)
- `app/Services/Internal/HelperService.php` - Private methods only
```

## Scope Options

### Default (Recent Changes)
Documents files changed in last 5 commits

### Specific Class
```
/update-docs OrderService
```
Documents all public methods in OrderService

### Directory
```
/update-docs app/Services
```
Documents all classes in directory

### API Only
```
/update-docs --api
```
Updates OpenAPI specification only

## Constraints
- NEVER modify README.md or CHANGELOG.md
- ALWAYS write documentation in English
- ALWAYS follow existing documentation style
- ALWAYS include @throws for exception-throwing methods
- ALWAYS run linter after adding documentation
- NEVER add unnecessary documentation to private methods
