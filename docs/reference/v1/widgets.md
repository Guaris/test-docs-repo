# Widgets (v1)

## The widget object

| Field               | Type    | Description                          |
|---------------------|---------|----------------------------------------|
| `id`                | string  | Unique widget identifier               |
| `name`              | string  | Display name                           |
| `sku`               | string  | Stock keeping unit                     |
| `price_cents`       | integer | Price in cents                         |
| `in_stock`          | boolean | Whether the widget is in stock         |
| `legacy_color_code` | string  | Single-letter color code (e.g. `RED`)  |
| `created_at`        | string  | ISO 8601 creation timestamp            |

## List widgets

`GET /widgets`

Returns a bare array of widget objects. No pagination.

```bash
curl https://api.acmewidgets.test/v1/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Create a widget

`POST /widgets`

```bash
curl -X POST https://api.acmewidgets.test/v1/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Standard Widget", "sku": "SW-1000", "price_cents": 1999}'
```

## Get / update / delete a widget

- `GET /widgets/{id}`
- `PATCH /widgets/{id}`
- `DELETE /widgets/{id}`
