# Security Rules

These rules are ALWAYS enforced. No exceptions.

## OWASP Top 10 (Laravel Focus)

### A01: Broken Access Control
- ALWAYS use Policies for authorization
- ALWAYS call `$this->authorize()` in controllers
- NEVER trust user-provided IDs without ownership verification
- NEVER expose internal IDs in URLs without scope validation
- ALWAYS use route model binding with scopes

```php
// GOOD
public function update(UpdateOrderRequest $request, Order $order): JsonResponse
{
    $this->authorize('update', $order);
    // ...
}

// BAD - no authorization
public function update(UpdateOrderRequest $request, Order $order): JsonResponse
{
    $order->update($request->validated());
}
```

### A02: Cryptographic Failures
- NEVER hardcode secrets, API keys, or credentials
- `.env` MUST be in `.gitignore`
- Use `config()` not `env()` in application code
- Use `Hash::make()` for passwords (bcrypt/argon2)
- Store API keys ONLY in environment variables
- HTTPS enforced in production

```php
// GOOD
$apiKey = config('services.stripe.key');

// BAD
$apiKey = env('STRIPE_KEY');
$apiKey = 'sk_test_xxx'; // hardcoded
```

### A03: Injection
- ALWAYS use Eloquent/Query Builder (parameterized queries)
- ALWAYS use `{{ }}` for output escaping in Blade
- NEVER use `{!! !!}` with user-provided content
- NEVER use `shell_exec()` or `exec()` with user input
- ALWAYS validate file uploads (extension, mime, size)

```php
// GOOD - Eloquent
User::where('email', $email)->first();

// BAD - Raw SQL with user input
DB::raw("SELECT * FROM users WHERE email = '$email'");

// GOOD - Blade escaping
{{ $user->name }}

// BAD - Unescaped user content
{!! $user->bio !!}
```

### A04: Insecure Design
- ALWAYS define `$fillable` on models (never empty `$guarded`)
- ALWAYS validate nested array inputs
- ALWAYS implement rate limiting on auth endpoints
- ALWAYS validate business logic in Services, not just FormRequest

```php
// GOOD
protected $fillable = ['name', 'email', 'phone'];

// BAD - allows mass assignment of ANY field
protected $guarded = [];

// GOOD - nested validation
public function rules(): array
{
    return [
        'items' => ['required', 'array'],
        'items.*.product_id' => ['required', 'exists:products,id'],
        'items.*.quantity' => ['required', 'integer', 'min:1'],
    ];
}
```

### A05: Security Misconfiguration
- `APP_DEBUG=false` in production
- Configure CORS properly (not `*` for origins)
- Set security headers (X-Frame-Options, CSP, X-Content-Type-Options)
- NEVER use default credentials
- Error messages NEVER expose internal details

```php
// config/cors.php - GOOD
'allowed_origins' => ['https://myapp.com'],

// BAD - allows any origin
'allowed_origins' => ['*'],
```

### A06: Vulnerable and Outdated Components
- Run `composer audit` regularly
- Run `npm audit` regularly
- Update dependencies to secure versions
- Monitor security advisories

### A07: Identification and Authentication Failures
- Implement password strength requirements
- Account lockout after failed attempts
- Session timeout configured
- CSRF protection enabled
- Secure session configuration

```php
// config/session.php
'secure' => env('SESSION_SECURE_COOKIE', true),
'http_only' => true,
'same_site' => 'lax',
```

### A08: Software and Data Integrity Failures
- Validate file uploads thoroughly
- Avoid deserialization of untrusted data
- Secure CI/CD pipeline

### A09: Security Logging and Monitoring Failures
- Log failed login attempts
- Log sensitive actions (permission changes, data exports)
- NEVER log sensitive data (passwords, tokens)

### A10: Server-Side Request Forgery (SSRF)
- Validate URLs from user input
- Block internal network access
- Whitelist allowed domains for external requests

## Laravel Specific Security

### FormRequest Validation
```php
final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true; // or custom logic
    }

    public function rules(): array
    {
        return [
            'customer_id' => ['required', 'exists:customers,id'],
            'items' => ['required', 'array', 'min:1'],
        ];
    }
}
```

### Policy Authorization
```php
final class OrderPolicy
{
    public function update(User $user, Order $order): bool
    {
        return $user->id === $order->user_id;
    }
}
```

### Secure File Upload
```php
public function rules(): array
{
    return [
        'avatar' => [
            'required',
            'file',
            'mimes:jpg,jpeg,png',
            'max:2048', // 2MB
        ],
    ];
}
```

## Security Checklist Commands

```bash
# Check for vulnerabilities
composer audit
npm audit

# Find hardcoded secrets
grep -r "password\s*=\s*['\"]" --include="*.php" app/
grep -r "api_key\s*=\s*['\"]" --include="*.php" app/

# Find raw queries
grep -r "DB::raw\|whereRaw\|selectRaw" --include="*.php" app/

# Find unescaped output
grep -r "{!!\s*\$" --include="*.blade.php" resources/views/

# Check .env is ignored
grep ".env" .gitignore
```
