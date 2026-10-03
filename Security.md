## Authentication

- Admin accounts use email/password authentication with JWT sessions.
- Customer portal accounts use passwordless mobile OTP and a separate JWT flow.
- Passwords are handled with bcryptjs.

## API hardening

The Node service uses Helmet, express-rate-limit and request logging. Upload handling is isolated through Multer middleware.

## CORS

Allowed origins are configured through environment variables. Production deployments should restrict origins to known application hosts.

## Secrets

Do not commit database passwords, JWT secrets, SMTP passwords or bootstrap admin credentials.

## Uploads

Uploaded documents/media should be stored in the configured upload directory and protected by authorization checks.

Review `SECURITY.md` before public deployment.
