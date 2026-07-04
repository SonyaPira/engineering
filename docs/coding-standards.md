# Coding Standards

This document defines required coding standards for Sonya Pira software projects. The goal is to make code easy to read, test, change, and operate.

## Naming

Names must communicate intent without requiring surrounding context.

- Repositories use lowercase, hyphen-separated names.
- Python files use `snake_case`.
- Python classes use `PascalCase`.
- Variables, functions, methods, and modules use `snake_case`.
- Constants use `UPPER_CASE`.
- Boolean names should read clearly, such as `is_active`, `has_access`, or `should_retry`.
- Avoid vague names such as `data`, `item`, `obj`, `temp`, or `manager` unless the surrounding context makes them precise.

## Folder Structure

Projects must use folders that reflect responsibility. A typical Python service separates:

- `domain` for business entities, value objects, and rules.
- `application` for use cases and orchestration.
- `infrastructure` for database, API, storage, messaging, and platform adapters.
- `interfaces` for HTTP routes, CLI commands, workers, or UI entry points.
- `config` for configuration loading and validation.
- `tests` for automated tests mirroring the production structure.
- `docs` for product and engineering documentation.

Folder names must describe stable responsibilities, not temporary implementation details.

## Imports

Imports must be explicit and organized:

- Standard library imports first.
- Third-party imports second.
- Application imports third.
- Avoid wildcard imports.
- Avoid import-time side effects.
- Keep dependency direction consistent with the architecture.
- Do not import infrastructure into domain modules.

Imports that create cycles reveal a design problem and must be fixed by moving responsibilities or defining interfaces.

## Functions

Functions should perform one coherent task. A function is too broad when its name needs "and" to describe it.

Required function standards:

- Use descriptive names.
- Type public parameters and return values.
- Validate inputs at boundaries.
- Return explicit values.
- Avoid hidden mutation unless mutation is the function purpose.
- Prefer early returns for invalid or terminal cases when they improve clarity.
- Keep branching understandable.

## Classes

Classes must model cohesive concepts. Do not create classes only to group unrelated helper functions.

Required class standards:

- Class names use `PascalCase`.
- Constructors establish valid state.
- Public methods expose meaningful behavior.
- Internal helper methods remain private by naming convention.
- Classes should depend on abstractions for external systems.
- Avoid inheritance unless it clearly models substitutable behavior.

## Exceptions

Exceptions must represent meaningful failure modes.

- Define custom exceptions for domain and application failures.
- Raise precise exceptions with actionable messages.
- Do not catch broad exceptions unless adding context, translating boundaries, or performing cleanup.
- Do not silently swallow exceptions.
- Preserve original exceptions when re-raising with context.

## Logging

Logs are operational tools. They must help diagnose behavior without exposing sensitive data.

Required logging standards:

- Log major lifecycle events.
- Log recoverable failures with enough context to investigate.
- Use structured fields when supported.
- Include correlation or request identifiers where available.
- Never log secrets, tokens, passwords, raw payment data, or private user content.
- Avoid excessive noisy logs inside tight loops.

## Type Hints

Type hints are required for:

- Public functions and methods.
- Service layer interfaces.
- Repository interfaces.
- Data transfer objects.
- Complex return values.
- Configuration objects.

Use clear domain types instead of unstructured dictionaries when data crosses layers.

## Docstrings

Docstrings are required for public modules, classes, functions, service interfaces, and non-obvious domain rules.

A good docstring explains:

- What the object does.
- Important parameters or return values.
- Failure behavior where relevant.
- Business rules that are not obvious from the name.

Do not use docstrings to restate code line by line.

## Comments

Comments must explain why, not what. Use comments for:

- Business context.
- Security-sensitive choices.
- Non-obvious performance tradeoffs.
- Compatibility constraints.
- Complex algorithms.

Remove misleading or stale comments immediately.

## Error Handling

Error handling must be explicit and user-safe.

- Validate external input before business logic.
- Convert low-level errors into domain or application errors at boundaries.
- Return clear user-facing messages without leaking internal details.
- Provide recovery instructions where possible.
- Record operational details in logs.

## Configuration

Configuration must be environment-specific, validated, and documented.

- Keep configuration separate from code.
- Validate configuration at startup.
- Fail fast when required configuration is missing.
- Use typed configuration objects.
- Document every required environment variable.
- Provide safe defaults only when they are truly safe.

## Environment Variables

Environment variables must be named consistently and documented.

- Use uppercase names with underscores.
- Prefix variables by application or domain when necessary.
- Never commit secrets.
- Distinguish required variables from optional variables.
- Document acceptable values, defaults, and operational impact.

## Dependency Management

Dependencies are long-term commitments.

- Add dependencies only when they provide meaningful value.
- Prefer mature, maintained libraries.
- Pin or constrain versions according to repository policy.
- Remove unused dependencies.
- Review licenses for compatibility.
- Review known vulnerabilities before release.

