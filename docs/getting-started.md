# Getting Started with Acme Widgets

> **Note:** Acme Widgets is a fictional product. This documentation exists
> purely as test fixture content — nothing here points at a real service.

Acme Widgets is a (fake) SaaS API for managing widget inventory and
customer orders. This guide gets you making your first request in a few
minutes.

## 1. Get an API token

Sign up for a sandbox account and grab an API token from your fictional
dashboard at `https://dashboard.acmewidgets.test`. Every request must
include it as a bearer token — see the [authentication guide](guides/authentication.md)
for details.

## 2. Make your first request

```bash
curl https://sandbox.api.acmewidgets.test/v2/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

A successful response looks like:

```json
{
  "data": [
    {
      "id": "wdg_1a2b3c",
      "name": "Standard Widget",
      "sku": "SW-1000",
      "price_cents": 1999,
      "status": "available",
      "created_at": "2026-01-15T10:00:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 20,
    "total_count": 1
  }
}
```

## 3. Create a widget

```bash
curl -X POST https://sandbox.api.acmewidgets.test/v2/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Deluxe Widget", "sku": "DW-2000", "price_cents": 4999}'
```

## Next steps

- Read the [API reference](reference/v2/overview.md) for the current version (v2)
- See the [authentication guide](guides/authentication.md)
- See the [pagination guide](guides/pagination.md) for listing large result sets
- Check the [changelog](changelog.md) if you're migrating from v1
