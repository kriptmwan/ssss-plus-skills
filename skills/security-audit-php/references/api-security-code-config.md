<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security Code Examples — SSRF, Configuration, Inventory, Consumption (API7–API10)

Full PHP vulnerable/secure examples for SSRF, misconfiguration, inventory management, and unsafe API consumption. Open when writing or reviewing the actual PHP fix; rules and detection patterns are in [api-security.md](api-security.md) and are not repeated here. The `Sunset: Sat, 01 Jun 2025` value in API9 is a format example only.

## API7:2025 - Server-Side Request Forgery (SSRF)

### Key API-Specific SSRF Patterns
```php
<?php

declare(strict_types=1);

// VULNERABLE: Webhook registration with no URL validation
class WebhookController
{
    public function register(Request $request): JsonResponse
    {
        $url = $request->toArray()['callback_url'];

        // Attacker registers http://169.254.169.254/latest/meta-data/ as callback
        $webhook = new Webhook($url, $request->getAttribute('authenticated_user'));
        $this->em->persist($webhook);
        $this->em->flush();

        return new JsonResponse(['id' => $webhook->getId()], 201);
    }
}

// VULNERABLE: Image/avatar URL fetch
class AvatarController
{
    public function importFromUrl(Request $request): JsonResponse
    {
        $url = $request->toArray()['avatar_url'];
        $imageData = file_get_contents($url); // SSRF - fetches any URL

        return new JsonResponse(['avatar' => base64_encode($imageData)]);
    }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Validate webhook URLs against allowlist and block internal networks
class WebhookController
{
    public function register(Request $request): JsonResponse
    {
        $url = $request->toArray()['callback_url'];

        if (!$this->urlValidator->isAllowedExternalUrl($url)) {
            return new JsonResponse(['error' => 'Invalid callback URL'], 400);
        }

        $webhook = new Webhook($url, $request->getAttribute('authenticated_user'));
        $this->em->persist($webhook);
        $this->em->flush();

        return new JsonResponse(['id' => $webhook->getId()], 201);
    }
}
```

## API8:2025 - Security Misconfiguration

### CORS Misconfiguration
```php
<?php

declare(strict_types=1);

// VULNERABLE: Wildcard CORS with credentials - browsers block this, but misconfiguration
// often manifests as reflecting the Origin header without validation
header('Access-Control-Allow-Origin: *');
header('Access-Control-Allow-Credentials: true'); // Browsers reject * with credentials

// VULNERABLE: Reflecting arbitrary Origin header
$origin = $_SERVER['HTTP_ORIGIN'] ?? '';
header('Access-Control-Allow-Origin: ' . $origin); // Reflects any origin
header('Access-Control-Allow-Credentials: true');
```
```php
<?php

declare(strict_types=1);

// SECURE: Explicit origin allowlist
final class CorsMiddleware
{
    private const array ALLOWED_ORIGINS = [
        'https://app.example.com',
        'https://admin.example.com',
    ];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $origin = $request->getHeaderLine('Origin');

        if ($request->getMethod() === 'OPTIONS') {
            $response = new Response(204);
        } else {
            $response = $handler->handle($request);
        }

        if (in_array($origin, self::ALLOWED_ORIGINS, true)) {
            $response = $response
                ->withHeader('Access-Control-Allow-Origin', $origin)
                ->withHeader('Access-Control-Allow-Credentials', 'true')
                ->withHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
                ->withHeader('Access-Control-Allow-Headers', 'Authorization, Content-Type')
                ->withHeader('Access-Control-Max-Age', '86400');
        }

        return $response;
    }
}
```

### Verbose Error Responses
```php
<?php

declare(strict_types=1);

// VULNERABLE: Leaking stack traces and internal details in production
class ErrorHandler
{
    public function handle(\Throwable $e): JsonResponse
    {
        return new JsonResponse([
            'error' => $e->getMessage(),
            'trace' => $e->getTraceAsString(),     // Exposes internal file paths
            'file' => $e->getFile(),                 // Exposes server directory structure
            'query' => $this->lastQuery,             // Exposes SQL queries
        ], 500);
    }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Environment-aware error handling
class ErrorHandler
{
    public function __construct(
        private readonly string $environment,
        private readonly LoggerInterface $logger,
    ) {}

    public function handle(\Throwable $e): JsonResponse
    {
        $errorId = bin2hex(random_bytes(8));
        $this->logger->error('API error', [
            'error_id' => $errorId,
            'exception' => $e,
        ]);

        if ($this->environment === 'dev') {
            return new JsonResponse([
                'error' => $e->getMessage(),
                'error_id' => $errorId,
                'trace' => $e->getTraceAsString(),
            ], 500);
        }

        // Production: generic message with correlation ID
        return new JsonResponse([
            'error' => 'An internal error occurred',
            'error_id' => $errorId,
        ], 500);
    }
}
```

### Unnecessary HTTP Methods
```php
<?php

declare(strict_types=1);

// VULNERABLE: Catch-all route responds to any HTTP method
#[Route('/api/users/{id}')]
public function handleUser(Request $request, int $id): JsonResponse
{
    // TRACE and other methods are accepted
    // ...
}

// SECURE: Explicit method restrictions
#[Route('/api/users/{id}', methods: ['GET', 'PUT'])]
public function handleUser(Request $request, int $id): JsonResponse
{
    // Only GET and PUT accepted; all others return 405 Method Not Allowed
    // ...
}
```

### Missing Security Headers
```
Content-Type: application/json; charset=utf-8
X-Content-Type-Options: nosniff
Cache-Control: no-store
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
```

## API9:2025 - Improper Inventory Management
```php
<?php

declare(strict_types=1);

// VULNERABLE: Old API version still active with known vulnerability
// /api/v1/users - no rate limiting, no auth, returns sensitive fields
// /api/v2/users - properly secured with auth, rate limiting, and field filtering
// v1 was never decommissioned

// VULNERABLE: Debug endpoint left in production
#[Route('/api/debug/phpinfo')]
public function debugInfo(): Response
{
    ob_start();
    phpinfo();
    $info = ob_get_clean();

    return new Response($info);
}

// VULNERABLE: Test endpoint with hardcoded credentials
#[Route('/api/test/login')]
public function testLogin(): JsonResponse
{
    $token = $this->auth->login('admin@example.com', 'test123');

    return new JsonResponse(['token' => $token]);
}
```
```php
<?php

declare(strict_types=1);

// SECURE: API version deprecation middleware
final class ApiVersionMiddleware
{
    private const array SUPPORTED_VERSIONS = ['v3', 'v2'];
    private const array DEPRECATED_VERSIONS = ['v2'];
    private const array REMOVED_VERSIONS = ['v1'];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $version = $this->extractVersion($request->getUri()->getPath());

        if (in_array($version, self::REMOVED_VERSIONS, true)) {
            return new JsonResponse([
                'error' => 'This API version has been removed',
                'migration_guide' => 'https://docs.example.com/api/migration',
            ], 410); // 410 Gone
        }

        $response = $handler->handle($request);

        if (in_array($version, self::DEPRECATED_VERSIONS, true)) {
            $response = $response
                ->withHeader('Deprecation', 'true')
                ->withHeader('Sunset', 'Sat, 01 Jun 2025 00:00:00 GMT')
                ->withHeader('Link', '<https://api.example.com/v3>; rel="successor-version"');
        }

        return $response;
    }

    private function extractVersion(string $path): string
    {
        if (preg_match('#/api/(v\d+)/#', $path, $matches)) {
            return $matches[1];
        }

        return 'unknown';
    }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Ensure debug/test routes are environment-gated
if ($_ENV['APP_ENV'] === 'dev') {
    $router->addRoute('GET', '/api/debug/routes', [DebugController::class, 'routes']);
}

// In Symfony: use the when() condition
// config/routes/dev/debug.yaml (only loaded in dev environment)
```

## API10:2025 - Unsafe Consumption of APIs
```php
<?php

declare(strict_types=1);

// VULNERABLE: Trusting third-party API response without validation
class PaymentService
{
    public function processPayment(Order $order): void
    {
        $response = $this->httpClient->request('POST', 'https://payment-provider.com/charge', [
            'json' => ['amount' => $order->getTotal(), 'currency' => 'USD'],
        ]);

        $data = json_decode($response->getBody()->getContents(), true);

        // Blindly trusting the response
        $order->setStatus($data['status']);           // Could be any string
        $order->setTransactionId($data['tx_id']);     // Could contain injection payload
        $order->setAmountCharged($data['charged']);   // Could differ from requested amount
        $this->em->flush();
    }
}

// VULNERABLE: Disabling SSL verification
$response = $this->httpClient->request('GET', $url, [
    'verify' => false, // Man-in-the-middle attack possible
]);
```
```php
<?php

declare(strict_types=1);

// SECURE: Validate and sanitize third-party API responses
class PaymentService
{
    public function processPayment(Order $order): void
    {
        $response = $this->httpClient->request('POST', 'https://payment-provider.com/charge', [
            'json' => ['amount' => $order->getTotal(), 'currency' => 'USD'],
            'verify' => true,          // Enforce TLS (default, but explicit is good)
            'timeout' => 10,           // Prevent hung connections
            'connect_timeout' => 5,
        ]);

        if ($response->getStatusCode() !== 200) {
            throw new PaymentException('Payment API returned non-200 status');
        }

        $data = json_decode($response->getBody()->getContents(), true, 512, JSON_THROW_ON_ERROR);

        // Validate response schema
        $status = $data['status'] ?? null;
        if (!in_array($status, ['success', 'failed', 'pending'], true)) {
            throw new PaymentException('Unexpected payment status: ' . var_export($status, true));
        }

        $txId = $data['tx_id'] ?? null;
        if (!is_string($txId) || !preg_match('/^[a-zA-Z0-9_-]{10,64}$/', $txId)) {
            throw new PaymentException('Invalid transaction ID format');
        }

        $charged = $data['charged'] ?? null;
        if (!is_numeric($charged) || (float) $charged !== (float) $order->getTotal()) {
            throw new PaymentException('Charged amount does not match order total');
        }

        $order->setStatus($status);
        $order->setTransactionId($txId);
        $order->setAmountCharged((float) $charged);
        $this->em->flush();
    }
}
```
