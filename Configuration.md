## Node API

Important environment groups include:

- `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- `JWT_SECRET`, `JWT_EXPIRES_IN`
- `CUSTOMER_JWT_SECRET`
- Bootstrap admin credentials
- `PORT`
- `ALLOWED_ORIGINS`
- `UPLOAD_DIR`
- SMTP configuration

## Analytics service

Configure allowed origins when frontend/API hosts differ from local defaults.

## Frontend

The API service configuration determines the Node and analytics service base URLs. The company/contact configuration is centralized in `frontend/src/config/company.js`.

> Keep secrets in environment files and never commit production credentials.
