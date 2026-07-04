# Sonya Pira Engineering Standards

This repository is the single source of truth for engineering practice across Sonya Pira software products. It defines how products are planned, designed, built, reviewed, released, documented, secured, and maintained.

Every future product repository must use this repository as its operating standard. Product teams may add domain-specific guidance inside their own repositories, but they may not weaken the standards defined here.

## Purpose

The engineering standard exists to make every product commercially reliable from the first commit. It prevents short-term code from becoming long-term risk, gives every contributor the same expectations, and makes quality measurable.

The standard is built around these outcomes:

- Products are maintainable by engineers who did not write the original code.
- Business logic is separated from frameworks, UI, storage, and infrastructure.
- Documentation is written as part of delivery, not after delivery.
- Releases are repeatable, auditable, and reversible.
- Security, privacy, performance, and accessibility are treated as product requirements.
- Code review verifies behavior, architecture, reliability, and operational readiness.

## Repository Contents

- [MASTER_PROMPT.md](MASTER_PROMPT.md) defines the permanent system prompt for future coding projects.
- [docs/engineering-guide.md](docs/engineering-guide.md) defines the complete engineering operating model.
- [docs/coding-standards.md](docs/coding-standards.md) defines required code quality rules.
- [docs/architecture-guide.md](docs/architecture-guide.md) defines clean architecture expectations.
- [docs/ui-ux-guide.md](docs/ui-ux-guide.md) defines professional interface standards.
- [docs/testing-guide.md](docs/testing-guide.md) defines verification requirements.
- [docs/git-workflow.md](docs/git-workflow.md) defines branching, commits, pull requests, and review.
- [docs/release-process.md](docs/release-process.md) defines release preparation and execution.
- [docs/naming-convention.md](docs/naming-convention.md) defines naming rules for repositories and code.
- [docs/project-template.md](docs/project-template.md) defines the expected structure for new projects.
- [docs/definition-of-done.md](docs/definition-of-done.md) defines completion criteria.
- [docs/security-guide.md](docs/security-guide.md) defines secure engineering rules.
- [docs/performance-guide.md](docs/performance-guide.md) defines performance engineering rules.
- [docs/documentation-guide.md](docs/documentation-guide.md) defines documentation quality standards.
- [docs/ai-coding-standards.md](docs/ai-coding-standards.md) defines rules for AI-assisted engineering work.
- [docs/repository-standards.md](docs/repository-standards.md) defines repository governance, metadata, automation, and branch protection.
- [docs/product-lifecycle.md](docs/product-lifecycle.md) defines lifecycle gates from idea through maintenance and retirement.
- [templates/](templates/) contains reusable product planning, repository, release, issue, and pull request templates.

## Required Usage

Every new software project must begin with:

1. A product requirements document using [templates/prd-template.md](templates/prd-template.md).
2. A repository README based on [templates/readme-template.md](templates/readme-template.md).
3. A changelog based on [templates/changelog-template.md](templates/changelog-template.md).
4. A project structure aligned with [docs/project-template.md](docs/project-template.md).
5. A review process aligned with [docs/git-workflow.md](docs/git-workflow.md).
6. A release process aligned with [docs/release-process.md](docs/release-process.md).
7. Completion checks aligned with [docs/definition-of-done.md](docs/definition-of-done.md).
8. Repository governance aligned with [docs/repository-standards.md](docs/repository-standards.md).
9. AI-assisted development rules aligned with [docs/ai-coding-standards.md](docs/ai-coding-standards.md).

## Non-Negotiable Principles

All projects must be treated as commercial products. The repository standard prohibits tutorial-grade code, throwaway prototypes, fake implementations, silent failures, undocumented behavior, and incomplete release practices.

Shipping means the product is understandable, testable, supportable, secure, observable, and ready for future extension.

## Governance

This repository is owned by the Sonya Pira engineering function. Changes require review by an accountable technical owner. Any proposed change must explain:

- The engineering problem being solved.
- The expected effect on future projects.
- Any migration work required by existing repositories.
- Whether the change strengthens or relaxes current standards.

Standards may evolve, but every change must preserve commercial engineering quality.

## Standards Enforcement

Every product repository must adopt the required guides before feature development begins. Pull requests that weaken security, testing, documentation, release traceability, accessibility, or architectural boundaries must be rejected until corrected.

The engineering standard is active policy, not reference material. A future project may add stricter rules, but it may not replace these rules with weaker local preferences.
