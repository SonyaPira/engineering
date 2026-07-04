# Git Workflow

This guide defines the Git workflow for Sonya Pira engineering repositories.

## Branch Naming

Branch names must be lowercase, hyphen-separated, and descriptive.

Allowed patterns:

- `feature/user-profile-settings`
- `fix/payment-timeout-handling`
- `docs/release-process`
- `refactor/reporting-service-boundary`
- `chore/dependency-upgrade`

Do not include personal names, vague labels, or long sentences in branch names.

## Commit Convention

Use conventional commits:

- `feat: add invoice export`
- `fix: handle expired invitation links`
- `docs: update deployment instructions`
- `test: add regression coverage for billing retry`
- `refactor: isolate account domain rules`
- `chore: upgrade lint configuration`

Commit messages must describe the user-visible, system, or maintenance effect of the change.

## Pull Requests

Every production change must use a pull request unless an emergency process is invoked.

A pull request must include:

- Summary of the change.
- Reason for the change.
- Testing evidence.
- Screenshots or recordings for UI changes.
- Migration notes where relevant.
- Release impact.
- Known risks.

## Code Review

Reviewers must check:

- Requirement satisfaction.
- Correctness.
- Architecture.
- Test coverage.
- Error handling.
- Security and privacy.
- Performance impact.
- Documentation.
- Release safety.

Review comments should be specific, respectful, and tied to product risk or maintainability.

## Release Tags

Use semantic version tags:

- `v1.0.0` for stable initial release.
- `v1.1.0` for backward-compatible feature releases.
- `v1.1.1` for backward-compatible fixes.
- `v2.0.0` for breaking changes.

Tags must point to reviewed, releasable commits.

## Versioning

Use semantic versioning:

- Major version for breaking changes.
- Minor version for backward-compatible features.
- Patch version for backward-compatible fixes.

Changelog entries must match versioned releases.

## Main Branch Protection

Production repositories should protect the main branch with:

- Required pull request review.
- Required status checks.
- Required up-to-date branch or merge queue where practical.
- Restricted force push.
- Restricted deletion.

## Emergency Changes

Emergency changes are allowed only for urgent production recovery. They must still be reviewed afterward, tested as soon as practical, and documented in the changelog or incident record.

