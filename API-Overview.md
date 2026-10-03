The Node API is organized as resource-specific Express routers.

## Route modules

- `analytics`
- `auth`
- `builders`
- `crm`
- `experts`
- `inquiries`
- `leads`
- `market`
- `notifications`
- `portal`
- `properties`
- `templates`

## Analytics API

The FastAPI service exposes routers for:

- `__init__`
- `journey`
- `market`
- `recommendations`
- `roi`

## Typical flow

```text
React page
  ↓ Axios
Express route
  ↓ middleware
Controller / service logic
  ↓
MySQL
```

Analytics requests can follow:

```text
React / Node
  ↓ HTTP
FastAPI router
  ↓
Calculation / recommendation logic
```

For exact request/response contracts, use the implementation in the corresponding route/controller module as the source of truth.
