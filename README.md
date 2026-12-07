# QATRA-PLATFORM711

Qatra is a water-tanker ordering and delivery platform.

## Target applications

- Customer mobile application (Flutter)
- Driver mobile application (Flutter)
- Responsive web administration dashboard
- Backend API (Django / Django REST Framework)
- PostgreSQL database

> These are the agreed target components. Check the implementation plan and repository contents before assuming a component is already implemented.

## Development

Active development takes place on the `development` branch. Keep `main` stable and merge through reviewed pull requests.

See [Implementation Plan](docs/IMPLEMENTATION_PLAN.md) for the repository audit, architecture, phases, and source-intake requirements.

## Security

Never commit real environment files, API tokens, passwords, private keys, signing credentials, service-account files, customer data, or production database dumps. Use deployment secret stores and provide only placeholder values in example configuration files.

See [Security Policy](SECURITY.md).
