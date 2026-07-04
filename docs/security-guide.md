# Security Guide

This guide defines secure engineering standards for Sonya Pira software projects.

## Security Principles

Security is a product requirement. It must be designed into architecture, implementation, review, testing, and operations.

Core principles:

- Least privilege.
- Defense in depth.
- Secure defaults.
- Explicit authorization.
- Minimal sensitive data collection.
- Safe logging.
- Dependency hygiene.
- Recovery readiness.

## Secrets

Secrets must never be committed to source control.

Secrets include:

- API keys.
- Passwords.
- Tokens.
- Private keys.
- Database credentials.
- Signing keys.
- Session secrets.

Use approved secret storage for deployed environments and local environment files excluded from Git for development.

## Authentication

Authentication must be implemented through approved libraries or services. Do not hand-roll password storage, token signing, or session management unless there is a reviewed security requirement.

Requirements:

- Use strong password hashing when passwords are stored.
- Use secure session settings.
- Rotate credentials when compromised.
- Support revocation where appropriate.
- Avoid exposing account existence unnecessarily.

## Authorization

Authorization must be enforced server-side. UI visibility is not access control.

Authorization checks must:

- Be explicit.
- Be tested.
- Apply to read and write operations.
- Protect object-level access.
- Fail closed by default.

## Input Validation

Validate all external input at boundaries:

- HTTP requests.
- CLI arguments.
- Webhooks.
- File uploads.
- Environment variables.
- Third-party API responses.

Validation must reject malformed, unexpected, or dangerous input before it reaches business logic.

## Data Protection

Sensitive data must be protected in storage, transit, logs, and exports.

Requirements:

- Use TLS for network communication.
- Encrypt sensitive data at rest where appropriate.
- Minimize retention.
- Restrict access.
- Mask sensitive fields in logs and UI.
- Document data export and deletion paths where relevant.

## Logging and Monitoring

Security-relevant events should be logged safely:

- Authentication failures.
- Permission denials.
- Sensitive data changes.
- Administrative actions.
- Suspicious rate patterns.

Logs must not contain secrets or private user content.

## Dependencies

Dependency security requires:

- Review before adding new dependencies.
- Regular vulnerability scanning.
- License compatibility review.
- Removal of unused packages.
- Prompt patching of critical vulnerabilities.

## Secure Review

Security review is required for:

- Authentication changes.
- Authorization changes.
- Payment or billing workflows.
- File upload handling.
- Personal data handling.
- Encryption or signing.
- External integrations.
- Administrative features.

