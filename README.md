# PhantomPay

A digital-wallet application prototype built with React, TypeScript, Firebase and Vite. The project explores wallet-style interfaces and common financial-app workflows such as account access, transfers, transaction history, savings, rewards and QR-based payment screens.

> **Important:** PhantomPay is a software prototype for learning and demonstration. It is not a licensed payment service, bank, stored-value facility or production-ready wallet. Payment-provider integrations in the code include mock/example behaviour and must not be presented as live money movement.

## Features represented in the application

- Email/password authentication and additional sign-in flows supported by Firebase Auth.
- Protected user routes and a separate admin route.
- Wallet dashboard and transaction-history interface.
- Transfer, deposit and withdrawal screens.
- Airtime/data, QR payment and savings screens.
- Loans, rewards, referrals, achievements and premium-plan interfaces.
- Firebase Firestore data access and application contexts.
- PWA-related installation support and an EVA assistant interface.

The presence of a screen or service module does not mean a live financial transaction is processed. For example, the mobile-money service contains mock provider configuration and placeholder API behaviour.

## Technology

- React 18 + TypeScript
- Vite
- Firebase Authentication
- Cloud Firestore
- React Router
- Tailwind CSS
- QR scanning / QR rendering libraries

## Screenshots

There are currently no committed, verified application screenshots in this repository. Add captures from a locally running build to the paths below; do not use mockups as proof of a working payment integration.

| Screen | Suggested file |
| --- | --- |
| Dashboard | `docs/screenshots/dashboard.png` |
| Transfer workflow | `docs/screenshots/transfer.png` |
| Transactions | `docs/screenshots/transactions.png` |
| QR payment screen | `docs/screenshots/qr-pay.png` |

## Run locally

### Requirements

- Node.js 18 or newer
- npm
- A Firebase project configured for this application

### 1. Clone and install

```bash
git clone https://github.com/Otieno2/PhantomPay.git
cd PhantomPay
npm install
```

### 2. Configure Firebase

Review `src/config/firebaseConfig.ts` and configure it with the web-app settings from a Firebase project you control. Do not commit private service credentials, service-account JSON files or API secrets.

Enable the Firebase Authentication providers you intend to test and configure Firestore. Review `firestore.rules` before deploying any rules. The repository's `env.example` and setup documentation may also contain integration-specific settings; use only credentials issued for your own accounts.

### 3. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### 4. Build for deployment

```bash
npm run build
npm run preview
```

Firebase Hosting is configured to serve the `dist` directory and rewrite application routes to `index.html`. Deploy only after reviewing authentication, Firestore rules, environment configuration and all payment-related code.

## Security and production-readiness notes

See [docs/SECURITY_MODEL.md](docs/SECURITY_MODEL.md) for the current security findings, target trust boundaries, and phased backend implementation plan.

This repository is not ready to handle real customer funds or sensitive financial information. Before any real-world deployment, the project would need, at minimum:

- A security review of authentication, authorization and Firestore rules.
- Server-side validation and transaction processing.
- Real provider integrations implemented according to provider documentation and credentials.
- Idempotency, reconciliation, audit logging, fraud controls and robust error handling.
- Secure handling of secrets outside the browser.
- Regulatory, licensing and provider approvals applicable to the service and jurisdiction.

Do not use real financial data or real payment credentials when testing this prototype.

## Repository layout

```text
src/
  components/   Shared UI, route guards and QR components
  config/       Firebase and application configuration
  contexts/     Authentication, wallet, admin and feature state
  pages/        Wallet and account screens
  services/     Service modules, including example integrations
  utils/        Supporting calculations and helpers
```

## Author

**Otieno Felix Opiyo** — [GitHub](https://github.com/Otieno2)
