# Documentation Guide

This guide defines documentation standards for Sonya Pira software projects.

## Documentation Purpose

Documentation makes software easier to use, operate, review, and change. It must be accurate, complete, and maintained with the code.

## Required Documentation

Every project must include:

- README.
- Changelog.
- Setup instructions.
- Configuration instructions.
- Testing instructions.
- Release instructions.
- Architecture notes where relevant.
- Operations notes where relevant.

## README Quality

A README must allow a qualified engineer to understand and run the project.

It must include:

- Product purpose.
- Main capabilities.
- Technology stack.
- Architecture overview.
- Local setup.
- Required configuration.
- Running the application.
- Running tests.
- Release or deployment process.
- Troubleshooting.
- Ownership and maintenance notes.

## Changelog Quality

A changelog must describe meaningful changes by version and date. It should include user-visible behavior, operational changes, security changes, migrations, and breaking changes.

## Architecture Documentation

Architecture documentation must explain:

- System responsibilities.
- Major layers.
- Dependency direction.
- Data flow.
- External systems.
- Important decisions.
- Tradeoffs.

Architecture docs should be updated when meaningful structure changes.

## Operational Documentation

Operational documentation should explain:

- Required services.
- Environment variables.
- Secrets management.
- Health checks.
- Logs and metrics.
- Deployment steps.
- Rollback or recovery.
- Support procedures.

## Writing Style

Documentation should be:

- Direct.
- Specific.
- Current.
- Structured with clear headings.
- Written for the next engineer.
- Free from vague promises.

Avoid unexplained acronyms, stale examples, and instructions that rely on hidden local knowledge.

## Documentation Review

Reviewers must verify documentation when behavior, setup, configuration, architecture, or release process changes. A change that alters how the product is used or operated must update documentation in the same pull request.

