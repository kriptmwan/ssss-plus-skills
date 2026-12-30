<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security Code Examples — GraphQL and REST

Full PHP vulnerable/secure examples for GraphQL introspection, depth/complexity, batching, field suggestions, N+1, and REST versioning, Content-Type, and HATEOAS. Open when writing or reviewing the actual PHP fix; rules and detection patterns are in [api-security.md](api-security.md) and are not repeated here.

## GraphQL-Specific Security

### Introspection Enabled in Production
```php
<?php

declare(strict_types=1);

// VULNERABLE: Introspection enabled in production
// An attacker can send: { __schema { types { name fields { name type { name } } } } }
// This reveals every type, field, and relationship in the API

// SECURE: Disable introspection in production (webonyx/graphql-php)
use GraphQL\GraphQL;
use GraphQL\Validator\Rules\DisableIntrospection;
use GraphQL\Validator\DocumentValidator;

if ($_ENV['APP_ENV'] === 'prod') {
    DocumentValidator::addRule(new DisableIntrospection());
}
```

### Query Depth and Complexity Limits
```graphql
# VULNERABLE: Deeply nested query causing N+1 and exponential load
{
  users {
    posts {
      comments {
        author {
          posts {
            comments {
              author {
                # ...infinite nesting
              }
            }
          }
        }
      }
    }
  }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Enforce query depth and complexity limits (webonyx/graphql-php)
use GraphQL\GraphQL;
use GraphQL\Validator\DocumentValidator;
use GraphQL\Validator\Rules\QueryDepth;
use GraphQL\Validator\Rules\QueryComplexity;

$validationRules = array_merge(
    DocumentValidator::defaultRules(),
    [
        new QueryDepth(7),           // Maximum nesting depth of 7
        new QueryComplexity(200),    // Maximum query complexity score of 200
    ]
);

$result = GraphQL::executeQuery(
    schema: $schema,
    source: $query,
    variableValues: $variables,
    validationRules: $validationRules,
);
```

### Batching Attacks
```json
// VULNERABLE: Batch of login attempts in a single request
[
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password1\") { token } }" },
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password2\") { token } }" },
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password3\") { token } }" }
]
```
```php
<?php

declare(strict_types=1);

// SECURE: Limit batch size without consuming the downstream request body.
// Read the PSR-7 stream, but rewind before/after so later handlers still see it.
final class GraphQLBatchMiddleware
{
    private const int MAX_BATCH_SIZE = 5;

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $stream = $request->getBody();
        if ($stream->isSeekable()) {
            $stream->rewind();
        }
        $raw = $stream->getContents();
        if ($stream->isSeekable()) {
            $stream->rewind();
        }

        try {
            $body = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
        } catch (\JsonException) {
            return new JsonResponse(['error' => 'Invalid JSON payload'], 400);
        }

        if (is_array($body) && array_is_list($body) && count($body) > self::MAX_BATCH_SIZE) {
            return new JsonResponse([
                'error' => 'Batch size exceeds maximum of ' . self::MAX_BATCH_SIZE,
            ], 400);
        }

        return $handler->handle($request);
    }
}
```

### Field Suggestion Information Leakage
```json
// Query: { users { pasword } }
// Response:
{
  "errors": [
    {
      "message": "Cannot query field 'pasword' on type 'User'. Did you mean 'password_hash' or 'password_reset_token'?"
    }
  ]
}
```
```php
<?php

declare(strict_types=1);

use GraphQL\Error\Error;
use GraphQL\Error\FormattedError;
use GraphQL\GraphQL;

// SECURE: Register a custom error formatter that strips the "Did you mean …?"
// suggestion tail from validation messages before returning errors to clients.
// Field suggestions leak the schema even when introspection is disabled.
$formatter = static function (Error $error): array {
    $formatted = FormattedError::createFromException($error);
    $formatted['message'] = preg_replace(
        '/\s*Did you mean[^?]*\?\s*$/u',
        '',
        (string) $formatted['message']
    );
    return $formatted;
};

$result  = GraphQL::executeQuery($schema, $query);
$output  = $result->setErrorFormatter($formatter)->toArray();
```

### N+1 Query DoS
```php
<?php

declare(strict_types=1);

// VULNERABLE: Each user's posts resolved individually (N+1)
$resolvers = [
    'User' => [
        'posts' => function (User $user): array {
            // Called once per user in the result set - if 100 users, 100 queries
            return $this->postRepository->findBy(['author' => $user->getId()]);
        },
    ],
];

// SECURE: Use DataLoader pattern to batch resolve
use GraphQL\Deferred;

$postLoader = new DataLoader(function (array $userIds): array {
    // Single query: SELECT * FROM posts WHERE author_id IN (?, ?, ...)
    $posts = $this->postRepository->findBy(['author' => $userIds]);

    // Group posts by user ID
    $grouped = [];
    foreach ($posts as $post) {
        $grouped[$post->getAuthorId()][] = $post;
    }

    return array_map(fn (int $id) => $grouped[$id] ?? [], $userIds);
});

$resolvers = [
    'User' => [
        'posts' => function (User $user) use ($postLoader): Deferred {
            $postLoader->load($user->getId());

            return new Deferred(fn () => $postLoader->resolve($user->getId()));
        },
    ],
];
```

## REST API Security

### Versioning Security
```php
<?php

declare(strict_types=1);

// SECURE: Apply security middleware to ALL active API versions
$app->group('/api', function (RouteCollectorProxy $group) {
    // Shared security middleware applied to entire /api group
    // This covers v1, v2, and all future versions
})->add(new AuthenticationMiddleware())
  ->add(new RateLimitMiddleware())
  ->add(new CorsMiddleware());
```

### Content-Type Validation
```php
<?php

declare(strict_types=1);

// VULNERABLE: No content-type validation - accepts any format
class ApiController
{
    public function create(Request $request): JsonResponse
    {
        // PHP itself only parses application/x-www-form-urlencoded and
        // multipart/form-data into $_POST. JSON/XML must be handled manually
        // or by framework middleware. $request->toArray() here relies on
        // whatever framework decoder is wired up — if that silently accepts
        // text/xml, you may end up with XXE or unexpected parser behavior.
        $data = $request->toArray();

        return new JsonResponse($data);
    }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Strict Content-Type enforcement middleware
final class ContentTypeMiddleware
{
    private const array ALLOWED_CONTENT_TYPES = [
        'application/json',
        'application/json; charset=utf-8',
    ];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        if (in_array($request->getMethod(), ['POST', 'PUT', 'PATCH'], true)) {
            $contentType = strtolower(trim($request->getHeaderLine('Content-Type')));

            if (!in_array($contentType, self::ALLOWED_CONTENT_TYPES, true)) {
                return new JsonResponse(
                    ['error' => 'Unsupported Content-Type. Use application/json.'],
                    415 // 415 Unsupported Media Type
                );
            }
        }

        return $handler->handle($request);
    }
}
```

### HATEOAS Abuse
```php
<?php

declare(strict_types=1);

// VULNERABLE: Dynamic link generation using user-controlled input
class OrderController
{
    public function show(Order $order, Request $request): JsonResponse
    {
        return new JsonResponse([
            'id' => $order->getId(),
            'total' => $order->getTotal(),
            '_links' => [
                'self' => $request->getUri() . '/orders/' . $order->getId(),
                // If the Host header is spoofed, links point to attacker's domain
                'cancel' => $request->getSchemeAndHttpHost() . '/api/orders/' . $order->getId() . '/cancel',
            ],
        ]);
    }
}
```
```php
<?php

declare(strict_types=1);

// SECURE: Use a configured base URL, not request-derived values
class OrderController
{
    public function __construct(
        private readonly string $apiBaseUrl, // Injected from config: 'https://api.example.com'
    ) {}

    public function show(Order $order): JsonResponse
    {
        $orderId = $order->getId();

        return new JsonResponse([
            'id' => $orderId,
            'total' => $order->getTotal(),
            '_links' => [
                'self' => ['href' => $this->apiBaseUrl . '/orders/' . $orderId],
                'cancel' => $order->isCancellable()
                    ? ['href' => $this->apiBaseUrl . '/orders/' . $orderId . '/cancel']
                    : null,
            ],
        ]);
    }
}
```
