# API Reference — v1

> **v1 is in maintenance mode.** New integrations should use
> [v2](../v2/overview.md). See the [changelog](../../changelog.md) for
> what changed.

Base URL: `https://api.acmewidgets.test/v1`

## Resources

- [Widgets](widgets.md) — `GET/POST /widgets`, `GET/PATCH/DELETE /widgets/{id}`
- [Orders](orders.md) — `GET/POST /orders`, `GET /orders/{id}`

## Authentication

All requests require a bearer token. See the [authentication guide](../../guides/authentication.md).
v1 tokens are unscoped.

## Errors

Errors are returned as JSON with a `code` and `message`:

```json
{
  "code": "not_found",
  "message": "The requested resource could not be found."
}
```

Full machine-readable definitions: [`api-specs/v1/openapi.yaml`](../../../api-specs/v1/openapi.yaml)
([JSON](../../../api-specs/v1/openapi.json)).
