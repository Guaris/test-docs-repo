# Pagination

> Pagination is new in **v2**. In v1, list endpoints returned a bare array
> with no pagination controls.

All list endpoints in v2 (`GET /widgets`, `GET /orders`, `GET /customers`)
accept two query parameters:

| Parameter  | Type    | Default | Description                        |
|------------|---------|---------|-------------------------------------|
| `page`     | integer | `1`     | Page number to retrieve (1-indexed) |
| `per_page` | integer | `20`    | Results per page (max `100`)        |

## Example

```bash
curl "https://api.acmewidgets.test/v2/widgets?page=2&per_page=50" \
  -H "Authorization: Bearer $ACME_API_TOKEN"
```

Responses are wrapped in a `data` array alongside a `pagination` object:

```json
{
  "data": [ { "...": "..." } ],
  "pagination": {
    "page": 2,
    "per_page": 50,
    "total_count": 134
  }
}
```

Use `total_count` together with `per_page` to compute the total number of
pages: `ceil(total_count / per_page)`.
