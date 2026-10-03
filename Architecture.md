```text
                    ┌─────────────────────┐
                    │ React 18 Frontend   │
                    │ Public / Admin /     │
                    │ Customer Portal      │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Node + Express API  │
                    │ Auth / CRM / Leads  │
                    │ Properties / Portal │
                    └───────┬───────┬─────┘
                            │       │
                       MySQL│       │HTTP
                            ▼       ▼
                    ┌──────────┐ ┌─────────────┐
                    │  MySQL   │ │ FastAPI     │
                    │ 8/MariaDB│ │ Analytics   │
                    └──────────┘ └─────────────┘
```

## API responsibilities

The Node API owns transactional application workflows such as authentication, properties, leads, CRM, inquiries, portal access, notifications and media.

## Analytics responsibilities

The Python service isolates calculation/analytics workloads such as ROI, recommendations, market intelligence and ownership journey.

## Frontend responsibilities

The React application contains the public discovery experience plus protected admin and customer portal interfaces.

