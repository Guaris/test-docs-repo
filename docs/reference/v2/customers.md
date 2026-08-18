# Customers (v2)

> Customers are a new resource in v2 — there is no v1 equivalent.

## The customer object

| Field        | Type   | Description                    |
|--------------|--------|----------------------------------|
| `id`         | string | Unique customer identifier       |
| `name`       | string | Customer's full name             |
| `email`      | string | Customer's email address         |
| `created_at` | string | ISO 8601 creation timestamp      |

## List customers

`GET /customers`

Supports `page` and `per_page` — see the [pagination guide](../../guides/pagination.md).

```bash
curl "https://api.acmewidgets.test/v2/customers?page=1&per_page=20" \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Create a customer

`POST /customers`

```bash
curl -X POST https://api.acmewidgets.test/v2/customers \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Jordan Rivera", "email": "jordan.rivera@example.test"}'
```

## Get a customer

`GET /customers/{id}`

Use the returned `id` as the `customer_id` when [creating an order](orders.md).
