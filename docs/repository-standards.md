# Repository Standards

This document defines required repository governance for Sonya Pira software projects. A repository is not production-ready until its structure, automation, metadata, and review controls are in place.

## Required Repository Metadata

Every repository must define:

- Clear repository name following the naming convention.
- README.
- Changelog.
- License.
- Owner or responsible team.
- Product lifecycle stage.
- Primary language and runtime.
- Release process.
- Support or escalation path.
- Security contact or review owner.

## Required Files

Every product repository must include:

- `README.md`.
- `CHANGELOG.md`.
- `LICENSE`.
- `.gitignore`.
- `.github/PULL_REQUEST_TEMPLATE.md`.
- `.github/ISSUE_TEMPLATE/`.
- Dependency manifest for the stack.
- Continuous integration workflow.
- `docs/` for product, architecture, configuration, operations, security, and release documentation.
- `tests/` or equivalent automated verification structure.

## Branch Protection

The main branch must require:

- Pull request review before merge.
- Passing required checks.
- Resolved review conversations.
- Restricted force push.
- Restricted deletion.
- Status checks that cover formatting, linting, tests, and security checks appropriate to the stack.

Emergency bypass must be documented and followed by review within one business day.

## Continuous Integration

Continuous integration must be deterministic and documented. Required checks include:

- Formatting.
- Linting.
- Type checking where supported by the stack.
- Unit tests.
- Integration tests when boundaries exist.
- Dependency vulnerability scanning.
- Documentation link validation when docs contain internal links.

Failing checks must block merge unless an accountable owner records an emergency exception.

## Version Control Hygiene

Repositories must not commit:

- Secrets.
- Local environment files.
- Virtual environments.
- Build output unless it is a release artifact intentionally stored in source control.
- Dependency caches.
- Coverage output.
- Operating-system metadata.
- Generated files without documented generation commands.

## Ownership and Maintenance

Every repository must identify who maintains it, how dependency updates are handled, how releases are approved, and how production incidents are escalated.

Unowned repositories must not accept production features until ownership is assigned.

## Archive and Retirement

Repositories that are no longer maintained must be archived only after:

- Users and dependent teams are notified.
- Data retention and deletion requirements are satisfied.
- Secrets and credentials are revoked.
- Running infrastructure is shut down or transferred.
- The README states the retirement status and replacement path.

