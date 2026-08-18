# Orders (v1)

## The order object

| Field        | Type    | Description                                              |
|--------------|---------|------------------------------------------------------------|
| `id`         | string  | Unique order identifier                                     |
| `widget_id`  | string  | The ordered widget's ID                                     |
| `quantity`   | integer | Number of units ordered                                     |
| `status`     | string  | One of `pending`, `shipped`, `delivered`, `cancelled`       |
| `created_at` | string  | ISO 8601 creation timestamp                                 |

## List orders

`GET /orders`

```bash
curl https://api.acmewidgets.test/v1/orders \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Create an order

`POST /orders`

```bash
curl -X POST https://api.acmewidgets.test/v1/orders \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"widget_id": "wdg_1a2b3c", "quantity": 3}'
```

## Get an order

`GET /orders/{id}`

Note: v1 has no concept of a customer — orders are not associated with a
customer record. See [Orders (v2)](../v2/orders.md) for `customer_id`.
