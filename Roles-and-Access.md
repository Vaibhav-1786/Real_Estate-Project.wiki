## Admin roles

| Role | Scope |
|---|---|
| `super_admin` | Full administrative access, including user management |
| `admin` | Operational admin/CRM management |
| `agent` | Sales/CRM workflows appropriate to an agent |

## Customer portal

Customer portal access is separate from admin authentication. Customers authenticate through OTP-based passwordless login and receive a customer-specific session token.

## Backend enforcement

Admin routes use admin JWT/RBAC middleware. Customer portal routes use customer authentication middleware. This separation prevents an admin token and customer token from being treated as interchangeable identities.
