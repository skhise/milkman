<<<<<<< HEAD
# Milkman Platform

Full-stack monorepo containing a module-based Node.js API and a React Native (CLI) mobile app that serves sellers, buyers, and super admins.

## Structure

- `api/` – Express + TypeScript backend, module-per-feature architecture (auth, sellers, customers, billing, etc.) wired for MySQL via Knex/Objection.
- `app/` – React Native CLI mobile client with role-aware navigation (seller/user/admin) and offline-first utilities.

## Backend Highlights

- Centralized routing under `src/routes` and feature modules under `src/modules/*`.
- Knex connection helper + Objection models ready for MySQL.
- Zod-powered validation and shared error handler.
- Placeholder services for: seller onboarding + verification, subscription management, billing/reminders, wallet/advance payments, analytics, ads, global reports, notifications, and offline daily delivery tracking.
- Scripts: `npm run dev`, `npm run build`, `npm start`.

### Next Steps

1. Implement Objection models/migrations for sellers, customers, products, daily entries, subscriptions, payments, ads, notifications.
2. Hook services to actual database queries + background jobs (auto-generate entries, monthly billing, reminders).
3. Wire integrations (email/SMS, push, file storage) via adapters.
4. Add authentication middleware + RBAC.

## Mobile App Highlights

- React Native CLI stack with React Navigation tabs per role (seller/user) and admin overview.
- Shared `AuthContext`, React Query, offline queue hook, storage helpers.
- Screens covering dashboards, customer management, billing/payments, reports, notifications, and analytics placeholders + ad sliders.
- Axios client configured for emulator-friendly API URL overrides (10.0.2.2 / localhost).

### Next Steps

1. Replace placeholder data with API calls (`/auth`, `/sellers`, `/customers`, etc.).
2. Implement PIN setup/reset, OTP flows, attachments upload, file downloads.
3. Add offline storage for daily delivery entries + sync strategy.
4. Polish UI themes, charts, and input validation.

## Development

```bash
# Backend
cd api
cp .env.example .env
npm run dev

# Mobile App
cd app
npm start          # Metro bundler
npm run android    # or npm run ios
```
=======
# milkman
>>>>>>> b80c6f28302bfb63e002df1068d8ef9d72cd7c6b
