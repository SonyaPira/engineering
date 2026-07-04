# Naming Convention

This document defines naming rules for Sonya Pira repositories, files, code, branches, and releases.

## Repository Names

Repository names must be:

- Lowercase only.
- Hyphen separated.
- Short.
- Readable.
- Specific to the product or function.
- Free of repeated brand name because the GitHub username already represents the brand.

Good examples:

- `engineering`
- `billing-service`
- `design-system`
- `content-dashboard`

Poor examples:

- `SonyaPiraBillingService`
- `sonya-pira-billing-service`
- `new_project`
- `app-final`
- `misc-tools`

## Python Files

Python files use `snake_case`.

Good examples:

- `payment_service.py`
- `invoice_repository.py`
- `user_permissions.py`

Avoid names that are too broad:

- `helpers.py`
- `utils.py`
- `common.py`

General utility files are allowed only when their purpose is specific and documented.

## Python Classes

Python classes use `PascalCase`.

Good examples:

- `PaymentService`
- `InvoiceRepository`
- `UserPermissionPolicy`
- `ExpiredInvitationError`

Class names should describe the concept, not the implementation trick.

## Variables and Functions

Variables, functions, methods, and modules use `snake_case`.

Good examples:

- `calculate_invoice_total`
- `is_subscription_active`
- `send_password_reset_email`
- `customer_id`

Avoid abbreviations unless they are standard in the domain.

## Constants

Constants use `UPPER_CASE`.

Good examples:

- `MAX_RETRY_ATTEMPTS`
- `DEFAULT_PAGE_SIZE`
- `SUPPORTED_LOCALES`

Constants should live close to the domain where they are used unless they are truly global configuration values.

## Branches

Branches use lowercase, hyphen-separated names with a type prefix.

Examples:

- `feature/account-export`
- `fix/session-expiry-message`
- `docs/security-guide`
- `refactor/payment-boundary`

## Releases

Release tags use semantic versioning with a leading `v`.

Examples:

- `v1.0.0`
- `v1.2.0`
- `v1.2.3`

## Naming Review

During review, rename unclear symbols before merge. A confusing name is a design issue because it transfers cognitive cost to every future reader.

