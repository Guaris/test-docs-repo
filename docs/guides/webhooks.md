# Webhooks

Acme Widgets can (fictionally) notify your application when events happen,
instead of you having to poll the API.

## Supported events

| Event                | Fired when...                          |
|----------------------|------------------------------------------|
| `widget.created`     | A widget is created                      |
| `widget.updated`     | A widget's fields change                 |
| `order.created`      | A new order is placed                    |
| `order.status_changed` | An order transitions status            |
| `customer.created`  | A customer is created (v2 only)          |

## Payload shape

```json
{
  "event": "order.status_changed",
  "created_at": "2026-02-01T09:30:00Z",
  "data": {
    "id": "ord_9z8y7x",
    "status": "shipped"
  }
}
```

## Verifying signatures

Every webhook request includes an `X-Acme-Signature` header, an HMAC-SHA256
digest of the raw request body using your webhook signing secret. Reject
any request whose signature does not match before processing it.

## Retries

Failed deliveries (any non-2xx response) are retried with exponential
backoff for up to 24 hours before being marked as failed.
