## Test docs repo

Fake documentation and API specs for a fictional product, **Acme Widgets**,
used as fixture content for testing docs tooling. Nothing in this repo
points at a real product or service.

### Layout

```
docs/
  getting-started.md       Quickstart guide
  guides/                  Topic guides (auth, pagination, webhooks)
  reference/
    v1/                    v1 API reference (maintenance mode)
    v2/                    v2 API reference (current)
  changelog.md             v1 -> v2 changes
api-specs/
  v1/openapi.{yaml,json}   v1 OpenAPI 3.0 spec
  v2/openapi.{yaml,json}   v2 OpenAPI 3.0 spec
```

### Start here

- [Getting started](docs/getting-started.md)
- [v1 API spec](api-specs/v1/openapi.yaml) ([JSON](api-specs/v1/openapi.json))
- [v2 API spec](api-specs/v2/openapi.yaml) ([JSON](api-specs/v2/openapi.json))
- [Changelog](docs/changelog.md)
