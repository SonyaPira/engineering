# Product Lifecycle Guide

This guide defines the lifecycle stages for Sonya Pira software products. Engineering work must be evaluated against the current lifecycle stage so the team can make appropriate decisions about scope, risk, documentation, support, and release readiness.

## Lifecycle Stages

Products move through these stages:

- Discovery.
- Design.
- Build.
- Private release.
- Production release.
- Operate.
- Improve.
- Deprecate.
- Retire.

Each stage has explicit exit criteria.

## Discovery

Discovery validates that the product problem is worth solving.

Exit criteria:

- User problem is documented.
- Business goal is documented.
- Success metrics are defined.
- Non-goals are defined.
- Risks are identified.
- Initial owner is assigned.

## Design

Design turns product intent into an implementation approach.

Exit criteria:

- Architecture is documented.
- Data model is reviewed.
- Security and privacy requirements are defined.
- UX workflow is defined.
- Test strategy is defined.
- Release approach is defined.
- Operational ownership is assigned.

## Build

Build creates production-quality implementation.

Exit criteria:

- Features satisfy acceptance criteria.
- Code follows architecture and coding standards.
- Tests cover expected, edge, failure, security, and regression paths.
- Documentation is updated.
- Changelog is updated.
- Pull request review is complete.

## Private Release

Private release limits exposure while validating real behavior.

Exit criteria:

- Release checklist is complete.
- Known limitations are documented.
- Feedback path is active.
- Logs and metrics are reviewed.
- Critical defects are resolved before broader release.

## Production Release

Production release makes the product available to its intended users.

Exit criteria:

- Version is tagged.
- Release evidence is recorded.
- Deployment is verified.
- Support path is active.
- Rollback or forward recovery plan is known.
- Post-release checks are complete.

## Operate

Operate keeps the product healthy.

Requirements:

- Monitor health, logs, metrics, dependencies, and user impact.
- Review incidents and defects.
- Keep documentation current.
- Apply security and dependency updates.
- Preserve data integrity and backups.

## Improve

Improve evolves the product based on user feedback, business needs, and operational evidence.

Changes must continue to follow the same requirement, review, testing, documentation, and release standards as initial development.

## Deprecate

Deprecation begins when a feature or product will be removed or replaced.

Exit criteria:

- Deprecation reason is documented.
- Replacement path is documented.
- Users and dependent systems are notified.
- Timeline is approved.
- Data export or migration path is defined.

## Retire

Retirement completes product shutdown.

Exit criteria:

- Users are migrated or notified.
- Data retention, export, and deletion obligations are satisfied.
- Credentials are revoked.
- Infrastructure is shut down.
- Repository status is updated.
- Final changelog or retirement note is recorded.

