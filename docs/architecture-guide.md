# Architecture Guide

This guide defines the architecture expectations for Sonya Pira software projects. The default architecture model is clean architecture with clear dependency direction and isolated business logic.

## Architecture Goals

Architecture must make the product easier to change. It should protect core business behavior from framework churn, vendor decisions, storage details, and interface changes.

Good architecture creates:

- Clear boundaries.
- Predictable dependencies.
- Testable business logic.
- Replaceable infrastructure.
- Reusable application services.
- Low coupling between features.

## Clean Architecture

Clean architecture organizes code so stable business rules sit at the center and volatile details sit at the edges.

The core rule is simple: dependencies point inward. Inner layers do not know about outer layers.

Typical layers:

- Domain layer.
- Application layer.
- Infrastructure layer.
- Interface layer.

## Domain Layer

The domain layer contains business truth.

Responsibilities:

- Entities.
- Value objects.
- Domain services.
- Business rules.
- Domain exceptions.
- Domain events when useful.

The domain layer must not depend on web frameworks, databases, HTTP clients, message queues, UI libraries, or environment variables.

## Application Layer

The application layer coordinates use cases. It does not own core business rules, but it applies them to workflows.

Responsibilities:

- Use case services.
- Transaction boundaries.
- Authorization orchestration.
- Input and output models for use cases.
- Repository or gateway interfaces.
- Application-level exceptions.

Application services should be easy to test with in-memory fakes.

## Infrastructure Layer

The infrastructure layer implements technical details.

Responsibilities:

- Database repositories.
- External API clients.
- File storage adapters.
- Email and notification adapters.
- Queue and job integrations.
- Framework-specific persistence models.
- Secrets and platform integrations.

Infrastructure depends inward on application interfaces. It must not define business policy.

## Interface Layer

The interface layer accepts input and returns output.

Responsibilities:

- HTTP routes and controllers.
- CLI commands.
- Worker entry points.
- UI interaction adapters.
- Webhook handlers.
- Request validation and response formatting.

Interfaces should be thin. They translate external requests into application use cases.

## Project Layers

A production repository should make responsibilities visible through folders. For a service:

```text
src/
  product_name/
    domain/
    application/
    infrastructure/
    interfaces/
    config/
tests/
  unit/
  integration/
docs/
```

For frontend applications, the same idea applies:

- Domain or model code contains business concepts.
- Services coordinate application behavior.
- Components render state and capture user intent.
- Data adapters communicate with APIs.

## Dependency Direction

Dependencies must flow toward stable policy:

- Interfaces may depend on application services.
- Application services may depend on domain rules and abstract interfaces.
- Infrastructure may depend on application interfaces and domain models.
- Domain depends on no outer layer.

Violations often appear as domain imports from frameworks, database objects passed into business rules, or controllers making business decisions.

## Business Logic Isolation

Business logic must be isolated from:

- UI components.
- HTTP request objects.
- Database queries.
- ORM models.
- Background job frameworks.
- Third-party API clients.
- Environment variable reads.

Isolation allows fast tests and safe product changes.

## Reusable Components

Reusable components must have stable contracts and narrow responsibilities. Do not create shared utilities until reuse is real and the abstraction is clear.

Reusable code should be:

- Independently testable.
- Documented at the public boundary.
- Free from product-specific hidden assumptions.
- Versioned or reviewed carefully when shared across repositories.

## Service Layer

The service layer is the primary home of application workflows.

Service methods should:

- Accept typed inputs.
- Validate workflow-level constraints.
- Call domain behavior.
- Coordinate repositories and external gateways.
- Return typed outputs.
- Raise known application exceptions.

Services should not know about HTTP status codes, button clicks, templates, or database sessions unless the project deliberately centralizes transactions there.

## Utilities

Utilities must remain small and generic. A utility that knows business concepts belongs in domain or application code.

Acceptable utilities include:

- Date and time helpers.
- Serialization helpers.
- Validation primitives.
- Formatting helpers.
- Retry helpers.

Utilities must be tested when they affect behavior.

## Models

Use distinct models for distinct purposes:

- Domain models represent business concepts.
- Persistence models represent storage schema.
- API models represent external contracts.
- View models represent UI rendering needs.

Do not use a single model type for every layer when it creates coupling.

## Configuration

Configuration belongs at application startup and dependency composition boundaries. Core business logic should receive configuration as typed values, not read it directly from the environment.

Configuration standards:

- Validate on startup.
- Document every required value.
- Keep secrets out of source control.
- Separate development, test, staging, and production concerns.

