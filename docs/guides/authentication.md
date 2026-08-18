# Authentication

Acme Widgets API uses bearer token authentication. Include your API token
in the `Authorization` header of every request:

```bash
curl https://api.acmewidgets.test/v2/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Token types

| Token type | Prefix    | Scope                              |
|------------|-----------|-------------------------------------|
| Sandbox    | `sk_test_` | Sandbox data only, safe for testing |
| Production | `sk_live_` | Real (fake) production data          |

## Rotating a token

Tokens can be rotated from the dashboard at any time. Revoking a token
takes effect immediately — in-flight requests using the old token will
receive a `401 Unauthorized` response:

```json
{
  "code": "unauthorized",
  "message": "Missing or invalid API token"
}
```

## Scopes

As of v2, tokens can be scoped to limit which resources they can access:

- `widgets:read` / `widgets:write`
- `orders:read` / `orders:write`
- `customers:read` / `customers:write` (new in v2)

v1 tokens are unscoped and implicitly have full access.
