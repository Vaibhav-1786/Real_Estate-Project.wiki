The customer portal is designed for leads/inquiries already known to the system.

## Login flow

```text
Enter mobile number
        ↓
Backend checks eligible lead/inquiry
        ↓
OTP issued
        ↓
Verify OTP
        ↓
Customer portal session
```

## Portal capabilities

- View own lead/inquiry records
- Track record status
- Message the sales team per record
- Upload/download documents associated with a record

## Authentication separation

Customer portal sessions use a separate JWT flow from admin authentication. This keeps customer access scoped to the customer-facing records rather than administrative resources.

## OTP delivery

SMTP can be configured for outbound OTP delivery. The README also documents local-development behavior when SMTP is not configured.
