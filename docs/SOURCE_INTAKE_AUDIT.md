# Qatra Source Intake Audit

Audit date: 2026-12-07
Source archives:
- QATRA_CUSTOMER_APP_V1.zip
- QATRA_DRIVER_V1.zip
- QATRA_ADMIN_SYSTEM_V1_AUDITED.zip

## Executive summary

The three supplied archives were readable and contain useful V1 source code. They are source packages, not installable release artifacts. No source archive has been uploaded into this public repository as part of this audit. The audit report records findings only; original archives remain unchanged.

## Inventory

### Customer application
- Root: `customer_app/`
- Flutter/Dart source: 24 Dart files
- Includes authentication, home, order creation, order history, tracking, profile, complaints, repositories, API client, Riverpod providers, routing, Android manifest/build configuration, and integration notes.
- Dependencies include Flutter Riverpod, Dio, GoRouter, secure storage, Geolocator, Google Maps, WebSocket channel, Intl.
- No APK/AAB and no Gradle wrapper scripts/wrapper directory.
- The only included widget test is a minimal placeholder; no meaningful application test suite was supplied.

### Driver application
- Root: `qatra_driver/`
- Flutter/Dart source: one large `lib/main.dart` plus project configuration.
- README documents login/registration, tanker selection, accepting orders, status progression, availability, and foreground GPS updates.
- README explicitly states background/terminated-app location tracking, document upload, chat, and push notifications are not implemented in V1.
- No APK/AAB, no Gradle wrapper, and no Dart tests supplied.

### Administration and backend archive
- Flutter admin source: `qatra_admin/`, with one large `lib/main.dart`.
- Backend: `qatra_backend/`, Django + Django REST Framework, PostgreSQL configuration, Channels/WebSockets, Redis, Docker Compose, and API/deployment documentation.
- Backend source includes accounts, fleet, orders, billing, support, and messaging apps.
- Python source files passed Python AST syntax parsing during intake.
- Existing Django tests are present for account registration/security and order flow.
- No APK/AAB and no Gradle wrapper supplied.

## Important scope mismatch

The agreed product decision specifies a **web administration system**. The supplied admin archive is a **Flutter application**, not a web dashboard. It must not be treated as satisfying the web-admin requirement. A responsive web admin frontend still needs to be designed/implemented or an explicit decision must be made to change the requirement.

## Integration and build blockers

1. The three packages are separate projects and have not yet been imported into this repository.
2. The driver and admin Flutter projects are highly concentrated into single `main.dart` files; refactoring and tests will be needed before safe expansion.
3. Android Gradle wrapper files are absent from all three Flutter archives; their `prepare_android.sh` instructions need validation in a real Flutter SDK environment.
4. Django migration files are absent. The backend README/Dockerfile describe generating migrations during image build or setup. Migrations should be generated, reviewed, committed, and applied as a controlled release step, not generated implicitly during production image build.
5. The admin archive contains Python `__pycache__` / `.pyc` artifacts that should be excluded from source control.
6. No GitHub Actions workflows were supplied.
7. Flutter/Dart SDKs and Django are not installed in this audit runtime. Therefore Flutter analysis/build/tests and Django tests were not executed. Python source syntax parsing succeeded, but this is not a substitute for running Django tests.

## Security and production-readiness findings

- No high-confidence hard-coded API token/private-key patterns were detected in the scanned source/config files. This limited scan is not a full secret audit.
- Backend settings default to `DEBUG=True` and a known unsafe fallback `SECRET_KEY`; production startup must fail closed unless a strong secret is configured and DEBUG is explicitly disabled.
- Docker Compose contains a development fallback database password. It must never be used for production.
- `.env.example` contains placeholder/development values only; keep real `.env` files out of Git.
- Customer integration notes correctly flag that client-supplied `distance_km` must not be trusted in production. The server must calculate or validate distance using a trusted route/service-area source.
- README notes that the admin dashboard does not currently edit tariffs and advanced role/account administration remains in Django Admin.
- Deployment documentation still requires HTTPS/WSS, CORS/CSRF/ALLOWED_HOSTS configuration, persistent media storage, backups/restore testing, monitoring, and secure admin bootstrap.

## Recommended next sequence

1. Preserve the three original ZIP archives and import their source trees to `development` without flattening or overwriting project folders.
2. Remove generated cache artifacts during import; keep only source and required project files.
3. Create and commit Django migrations after dependency/runtime validation.
4. Align the actual API behavior with the documented contract; run backend tests and add authorization, pricing, state-transition, and WebSocket tests.
5. Run Flutter pub resolution, analyze, widget/unit tests, and Android builds for customer and driver apps.
6. Decide/implement the required responsive web administration dashboard; do not silently substitute the Flutter admin app.
7. Add CI workflows, branch protection, secret scanning/push protection where available, and production-safe configuration checks.
8. Only then configure Railway or another production host, secrets, database, Redis, domain, HTTPS, backups, and monitoring.

## Status

Audit completed from the supplied archives. Source import, runtime test execution, deployment, and production readiness are not yet complete.
