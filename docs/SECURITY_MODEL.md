# PhantomPay Security Model

## Status

PhantomPay is an educational wallet-interface prototype. It must not process real funds, store real payment credentials, or be represented as a production financial service.

This document records the current security gaps and the intended architecture. It is not evidence that the backend controls described below have already been implemented.

## Current architecture findings

The current client application performs wallet-related writes from the browser. In particular, wallet workflows create transaction documents and update user wallet balances through Firestore helper functions. The current Firestore rules allow authenticated users to write to their own user documents, transaction documents, wallet documents, savings documents, and several other user-owned records.

This is unsafe for financial state. A user controls their browser and can modify requests made by the application. Hiding buttons, checking balances in React, or requiring a user to be signed in does not make a balance update trustworthy.

The Cloud Functions entry point currently contains only the generated starter template. It does not yet provide trusted transaction-processing endpoints. The admin configuration also previously included a fallback secret in frontend code. That fallback has now been removed, and client-side admin secret validation deliberately rejects all codes. Admin withdrawals and transfers are therefore disabled until trusted server-side authorization and processing are implemented.

There are also collection-name inconsistencies that must be resolved before tightening rules. The rules refer to collections such as `wallets`, `savings`, `adminWallet`, `revenueRecords`, and `platformStats`, while application helpers also use names such as `users`, `savingsAccounts`, `admin_wallet`, `revenue_records`, `revenue`, and `platform_stats`. These names must be mapped to the actual data model; rules for a different collection do not protect the collection the application really uses.

## Security boundary

The browser is an untrusted client. It may:

- Sign in through Firebase Authentication.
- Read its own permitted profile and wallet summary.
- Submit a request to perform an operation.
- Display the result returned by the trusted backend.

The browser must not be authoritative for:

- Wallet balances or available funds.
- Transaction status or transaction history creation.
- Fees, rewards, interest, referral earnings, or revenue.
- Admin wallet balances, revenue records, or platform statistics.
- Whether a deposit, withdrawal, or external payment actually succeeded.

## Target architecture

1. **Authenticated request:** The client calls a server-side Firebase Function using the Firebase Authentication identity token.
2. **Server-side validation:** The function verifies the caller, validates the request shape, checks amount limits and operation permissions, and rejects malformed or unauthorized requests.
3. **Authoritative transaction:** The function uses the Admin SDK to run a Firestore transaction. It reads the current account state, verifies sufficient funds where applicable, applies the ledger entries, and writes the resulting balance and transaction record atomically.
4. **Idempotency:** Every money-operation request includes a unique idempotency key. Repeating the same request must not apply the operation twice.
5. **Provider confirmation:** Deposits and withdrawals remain pending until a trusted provider callback or reconciliation process confirms the external movement. A client-side success screen is never proof of payment.
6. **Audit trail:** Financial events are append-only. Corrections use reversal or adjustment entries rather than silently rewriting historical transactions.
7. **Authorization:** Admin privileges come from server-managed custom claims or an equivalent trusted role store, not a hard-coded email check or a secret embedded in frontend code.
8. **Least privilege:** Firestore client rules permit users to read only the data they are entitled to see. Clients cannot directly write financial balances, ledger entries, transaction status, or administrative totals.

## Proposed operation endpoints

The first backend slice should implement only the smallest demonstrable operation:

- `createDemoTransfer`: validates a demo transfer request and atomically records a simulated debit/credit between two test accounts.
- `getWalletSummary`: returns the authenticated user's permitted wallet summary.
- `listTransactions`: returns only the authenticated user's transaction history.

The demo transfer endpoint must be clearly labelled as simulated. It must not connect to a real payment rail or imply that money has moved.

Deposits, withdrawals, mobile-money integrations, loans, and interest calculations should remain disabled or explicitly simulated until provider integration, reconciliation, fraud controls, compliance requirements, and operational monitoring have been designed and reviewed.

## Phased implementation plan

### Phase 1 — Establish the data model

- Inventory every Firestore collection and document shape used by the application.
- Resolve collection-name mismatches between Firestore rules and client helpers.
- Separate profile data from financial account state.
- Define a transaction/ledger schema and ownership rules.

### Phase 2 — Move authority to the backend

- Implement a callable Cloud Function for one simulated transfer.
- Use Firebase Admin SDK and Firestore transactions.
- Add idempotency and server-side validation.
- Remove direct client writes to balances and transaction records.

### Phase 3 — Lock down Firestore

- Add emulator-based rules tests for authenticated users, other users, and administrators.
- Deny direct client writes to financial collections.
- Restrict profile updates to explicitly permitted fields.
- Verify that users cannot promote themselves to admin or alter protected flags.

### Phase 4 — Prove behaviour

- Test insufficient funds, duplicate requests, concurrent transfers, invalid amounts, unauthorized access, and failed writes.
- Verify ledger entries and balances remain consistent.
- Run lint, type-check, unit tests, rules tests, and production build in CI.

## Acceptance criteria

PhantomPay should not be described as having secure wallet transactions until:

- The client cannot directly change financial balances or transaction records.
- Trusted server code validates and commits financial operations atomically.
- Duplicate requests cannot create duplicate transfers.
- Firestore rules tests prove cross-user access is denied.
- CI runs the tests and build successfully.

Until then, all wallet operations are demonstrations only.
