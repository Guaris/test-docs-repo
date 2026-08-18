# Changelog

## v2.0.0 — 2026-02-01

**New**

- Added the `Customer` resource: `GET/POST /customers`, `GET /customers/{id}`
- Added pagination (`page`, `per_page`) to all list endpoints
- Orders can now reference a customer via `customer_id`
- Widgets gained a `status` field (`available` / `backordered` / `discontinued`)
- Widgets gained a structured `color` object (`{ name, hex }`)
- API tokens can now be scoped per-resource (e.g. `widgets:read`)

**Deprecated**

- `Widget.legacy_color_code` is deprecated in favor of `Widget.color`. It
  remains present in v2 responses for backward compatibility but will be
  removed in a future major version.
- `Widget.in_stock` (boolean) has been superseded by `Widget.status` and is
  no longer returned in v2.

**Breaking changes from v1**

- List endpoints (`GET /widgets`, `GET /orders`) now return an object with
  `data` and `pagination` keys instead of a bare array.

See [v1 reference](reference/v1/overview.md) and [v2 reference](reference/v2/overview.md)
for full details, or diff [`api-specs/v1/openapi.yaml`](../api-specs/v1/openapi.yaml)
against [`api-specs/v2/openapi.yaml`](../api-specs/v2/openapi.yaml) directly.

## v1.0.0 — 2025-06-10

- Initial release: `Widget` and `Order` resources.
