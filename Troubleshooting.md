## Node API is unavailable

- Confirm MySQL is running.
- Check `.env` database settings.
- Run `npm install`.
- Confirm port 5000 is free.

## Analytics docs do not open

Confirm the FastAPI service is running on port 8000 and visit `/docs`.

## Frontend API calls fail

The CRA development proxy targets the Node API. Confirm the API is running on port 5000 and inspect `frontend/src/services/api.js`.

## Customer OTP does not arrive

Check SMTP configuration. In local development, the README documents fallback behavior when SMTP is not configured.

## Upload problems

Check `UPLOAD_DIR`, filesystem permissions and the upload middleware.

## Database errors

Run the base schema first, then the migration files in order, then regenerate/load seed data.
