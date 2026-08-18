# Widgets (v2)

## The widget object

| Field               | Type    | Description                                                        |
|---------------------|---------|----------------------------------------------------------------------|
| `id`                | string  | Unique widget identifier                                              |
| `name`              | string  | Display name                                                         |
| `sku`               | string  | Stock keeping unit                                                    |
| `price_cents`       | integer | Price in cents                                                        |
| `status`            | string  | One of `available`, `backordered`, `discontinued` *(new in v2)*      |
| `color`             | object  | `{ name, hex }` *(new in v2)*                                         |
| `legacy_color_code` | string  | **Deprecated.** Use `color` instead.                                  |
| `created_at`        | string  | ISO 8601 creation timestamp                                           |

> `in_stock` (boolean) from v1 has been replaced by the more expressive
> `status` field.

## List widgets

`GET /widgets`

Supports `page` and `per_page` query params — see the
[pagination guide](../../guides/pagination.md).

```bash
curl "https://api.acmewidgets.test/v2/widgets?page=1&per_page=20" \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

## Create a widget

`POST /widgets`

```bash
curl -X POST https://api.acmewidgets.test/v2/widgets \
  -H "Authorization: Bearer $ACME_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Deluxe Widget", "sku": "DW-2000", "price_cents": 4999, "status": "available"}'
```

## Get / update / delete a widget

- `GET /widgets/{id}`
- `PATCH /widgets/{id}`
- `DELETE /widgets/{id}`
