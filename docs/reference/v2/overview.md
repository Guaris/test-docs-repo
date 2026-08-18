# API Reference — v2

Base URL: `https://api.acmewidgets.test/v2`

v2 is the current version. If you're coming from v1, read the
[changelog](../../changelog.md) first.

## Resources

- [Widgets](widgets.md) — `GET/POST /widgets`, `GET/PATCH/DELETE /widgets/{id}`
- [Orders](orders.md) — `GET/POST /orders`, `GET /orders/{id}`
- [Customers](customers.md) — `GET/POST /customers`, `GET /customers/{id}` *(new in v2)*

## What's new in v2

- **Pagination** on all list endpoints — see the [pagination guide](../../guides/pagination.md)
- **Customers** as a first-class resource
- Orders can now be linked to a customer via `customer_id`
- Widgets gained a `status` field and a structured `color` object
- `legacy_color_code` on widgets is deprecated

## Authentication

All requests require a bearer token, optionally scoped to specific
resources. See the [authentication guide](../../guides/authentication.md).

## Errors

Errors are returned as JSON with a `code` and `message`, same shape as v1:

```json
{
  "code": "not_found",
  "message": "The requested resource could not be found."
}
```

Full machine-readable definitions: [`api-specs/v2/openapi.yaml`](../../../api-specs/v2/openapi.yaml)
([JSON](../../../api-specs/v2/openapi.json)).
