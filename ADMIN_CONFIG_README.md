# Admin UI Configuration (Prototype)

## Current status

PhantomPay's admin interface is a prototype. The email list below is used for client-side UI visibility only; it is not a trusted authorization mechanism.

**Admin withdrawals and transfers are disabled.** The former frontend secret-code check has been removed because any value embedded in a browser bundle or public repository can be discovered. A frontend environment variable does not make a secret private.

## Current configuration

The optional `REACT_APP_ADMIN_EMAILS` setting controls which email addresses the prototype treats as admin for displaying the admin interface:

```bash
REACT_APP_ADMIN_EMAILS=admin@example.com
```

Do not rely on this setting to protect data or authorize privileged operations.

## Requirements before enabling real admin operations

1. Assign admin roles using Firebase Authentication custom claims from a trusted server environment.
2. Verify admin claims in Cloud Functions before every privileged operation.
3. Enforce access in Firestore Security Rules; hiding a route is not authorization.
4. Move wallet withdrawals, transfers, revenue updates, and platform-statistics writes to trusted server code.
5. Add audit logs and tests for unauthorized users and privilege escalation.

Never put service-account credentials, private API keys, signing secrets, or admin passwords in frontend environment variables.
