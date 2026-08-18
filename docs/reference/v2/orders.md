# Orders (v2)

## The order object

| Field         | Type    | Description                                            |
|---------------|---------|------------------------------------------------------------|
| `id`          | string  | Unique order identifier                                     |
| `widget_id`   | string  | The ordered widget's ID                                     |
| `customer_id` | string  | The ordering customer's ID *(new in v2)*                     |
| `quantity`    | integer | Number of units ordered                                     |
| `status`      | string  | One of `pending`, `shipped`, `delivered`, `cancelled`        |
| `created_at`  | string  | ISO 8601 creation timestamp                                  |

## List orders

`GET /orders`

Supports `page` and `per_page` — see the [pagination guide](../../guides/pagination.md).

```bash
curl "https://api.acmewidgets.test/v2/orders?page=1&per_page=20" \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Create an order

`POST /orders`

```bash
curl -X POST https://api.acmewidgets.test/v2/orders \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"widget_id": "wdg_1a2b3c", "customer_id": "cus_4d5e6f", "quantity": 3}'
```

## Get an order

`GET /orders/{id}`

See [Customers](customers.md) for the linked `customer_id` resource.
