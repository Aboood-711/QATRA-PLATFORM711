# Qatra Platform — Implementation Plan

## Project objective

Build a production-ready water-tanker ordering and delivery platform with three user-facing applications:
- Customer application
- Driver application
- Web administration dashboard

The implementation will extend the existing project assets when they are supplied. Do not replace or discard existing source code without an explicit review and migration plan.

## Agreed delivery constraints

- Development is performed from a mobile phone using browser-based/cloud development tools.
- GitHub repository remains public.
- All implementation work is committed to the `development` branch.
- `main` is kept separate from active development and receives changes only through reviewed pull requests.
- Never commit real credentials, private keys, signing files, customer data, or production database dumps.

## Target architecture

| Component | Target technology | Notes |
|---|---|---|
| Customer app | Flutter | Android-first; confirm iOS scope before release |
| Driver app | Flutter | Driver onboarding, availability, assigned jobs, delivery status |
| Admin dashboard | Responsive web application | Role-based access and operational oversight |
| Backend/API | Django + Django REST Framework | Authentication, orders, dispatch, pricing, payments integration |
| Database | PostgreSQL | Production data store |
| Hosting | Railway (candidate) | Deploy only after environment and security review |
| CI/build | GitHub Actions | Automated checks and Android build artifacts |

This is the agreed target architecture, not a claim that these components already exist in the repository.

## Implementation phases

### Phase 0 — Repository and source intake
- Inventory all source files and archives.
- Identify existing apps, backend, database schema, integrations, and build instructions.
- Detect accidental secrets before importing files.
- Record current state and preserve original assets.

### Phase 1 — Architecture and foundation
- Define domain model and API contracts.
- Establish Django project, PostgreSQL configuration, environment handling, and migrations.
- Establish Flutter app structure and shared design system.
- Establish admin dashboard structure and role model.

### Phase 2 — Core business workflows
- Customer registration and address management.
- Tanker/catalogue and service-area availability.
- Quote/order creation and order tracking.
- Driver onboarding, assignment, status updates, and proof of delivery.
- Admin dispatch, pricing, customer/driver management, and reporting.

### Phase 3 — Integrations
- Maps and location services.
- Notifications (push/SMS as selected).
- Payment provider (to be selected and configured with secrets stored outside Git).
- Operational monitoring and audit logging.

### Phase 4 — Quality and production readiness
- Unit, API, integration, and end-to-end tests.
- Security review, access control, backup/restore, and failure handling.
- Android release builds and deployment runbooks.
- Staged production rollout and monitoring.

## Current repository audit — 2026-12-07

The `development` branch currently contains only:
- `.gitignore`
- `README.md`
- `SECURITY.md`

No Flutter app, Django backend, web dashboard, database migrations, or CI workflows were present in the inspected repository tree.

The repository's default branch is `main`; `development` exists and is currently unprotected. Branch protection and automated secret scanning still need to be configured in GitHub settings.

## Required source intake before implementation

Upload the existing project source archives or push the original source directories to a separate intake branch. Include, where available:
- Customer Flutter app
- Driver Flutter app
- Admin web app
- Backend/API
- Database schema or migrations
- Existing documentation and environment variable names (never real values)

Do not upload production databases, real `.env` files, signing credentials, service-account JSON files, or private keys.

## Acceptance criteria

A phase is complete only when its source changes are committed to `development`, automated checks pass, and the result is reviewed. Production readiness requires tested deployment, backups, access controls, observability, and a documented rollback path.
