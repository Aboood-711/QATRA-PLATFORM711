# Security Policy

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues.

Report suspected vulnerabilities privately to the repository owner through GitHub's private vulnerability reporting feature, if enabled, or another private channel agreed with the project maintainers.

Include:
- A clear description of the issue and its potential impact
- Steps to reproduce the issue
- Any relevant logs or screenshots, with secrets and personal data removed

Please allow maintainers reasonable time to investigate and prepare a fix before public disclosure.

## Secret handling

- Never commit real `.env` files, passwords, API tokens, private keys, signing keys, or service-account credentials.
- Store deployment credentials in the hosting provider's secret manager or GitHub Actions secrets.
- Rotate any credential that may have been exposed.
- Keep `.env.example` files limited to non-secret placeholder values.
