# Project Template

This document defines the required baseline structure for future Sonya Pira software repositories.

## Required Root Files

Every project repository must include:

```text
README.md
CHANGELOG.md
LICENSE
docs/
tests/
```

Application repositories must also include stack-specific configuration files for formatting, linting, testing, type checking, dependency management, and continuous integration.

## Recommended Python Service Structure

```text
project-name/
  README.md
  CHANGELOG.md
  LICENSE
  pyproject.toml
  src/
    project_name/
      __init__.py
      domain/
      application/
      infrastructure/
      interfaces/
      config/
  tests/
    unit/
    integration/
  docs/
    architecture.md
    operations.md
    configuration.md
```

## Folder Responsibilities

- `domain` contains business concepts and rules.
- `application` contains use cases and orchestration.
- `infrastructure` contains external system adapters.
- `interfaces` contains HTTP, CLI, worker, or UI entry points.
- `config` contains typed configuration loading.
- `tests` contains automated test coverage.
- `docs` contains product and operational documentation.

## Required README Sections

Each README must include:

- Product purpose.
- Features.
- Architecture overview.
- Setup.
- Configuration.
- Running locally.
- Testing.
- Deployment or release.
- Maintenance notes.
- Security notes.

## Required Documentation

Projects must document:

- Architecture.
- Configuration.
- External dependencies.
- Data model where relevant.
- Operational procedures.
- Release process.
- Known limitations that affect users or operators.

## Required Automation

Projects should include commands for:

- Install dependencies.
- Format code.
- Lint code.
- Type check where applicable.
- Run tests.
- Build artifacts.
- Run locally.

The commands must be documented and reproducible.

## Acceptance of a New Repository

A new repository is accepted only when:

- The structure is complete.
- The README is usable.
- The changelog exists.
- The license exists.
- The test command runs.
- The architecture follows this standard.
- Configuration is documented.
- The first commit contains no fake implementation.

