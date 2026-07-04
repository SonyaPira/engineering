# Release Process

This guide defines the standard release process for Sonya Pira software products.

## Release Goals

Releases must be predictable, reversible where practical, and documented. A release is not complete when deployment starts. It is complete when production behavior has been verified and any follow-up actions are known.

## Release Types

Common release types:

- Feature release.
- Patch release.
- Security release.
- Documentation release.
- Internal standards release.

Each release type requires versioning, changelog updates, and verification appropriate to its risk.

## Pre-Release Requirements

Before release:

- Scope is confirmed.
- Version is selected.
- Automated checks pass.
- Manual checks are complete where required.
- Changelog is updated.
- Documentation is updated.
- Configuration changes are documented.
- Migration steps are reviewed.
- Rollback or recovery plan is documented.
- Stakeholders are informed where relevant.

## Version Selection

Use semantic versioning:

- Major release for breaking changes.
- Minor release for backward-compatible features.
- Patch release for backward-compatible fixes.

When in doubt, choose the version that communicates risk most clearly to consumers.

## Changelog

The changelog must describe user-visible, operational, security, and migration-relevant changes.

Each release entry should include:

- Added.
- Changed.
- Fixed.
- Removed.
- Security.
- Migration notes when relevant.

Only include categories that apply.

## Deployment

Deployment steps must be repeatable. Avoid relying on unrecorded local actions.

Deployment instructions should include:

- Target environment.
- Required approvals.
- Build artifact or commit.
- Configuration changes.
- Database migrations.
- Deployment command or platform action.
- Verification checks.

## Rollback and Recovery

Every meaningful release must define how the team recovers from failure.

Recovery planning may include:

- Reverting the deployment.
- Rolling back database changes.
- Disabling a feature flag.
- Restoring from backup.
- Reprocessing jobs.
- Communicating user impact.

Some migrations cannot be safely rolled back. In those cases, define a forward recovery plan.

## Post-Release Verification

After release:

- Verify health checks.
- Verify critical user workflows.
- Review logs for errors.
- Confirm background jobs are running.
- Confirm metrics are stable.
- Record release outcome.

## Release Approval

Release approval means the responsible owner confirms the product is ready for users and support. Approval must be based on evidence, not optimism.

