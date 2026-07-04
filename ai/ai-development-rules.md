# AI Development Rules

This document defines permanent rules for AI-assisted software development at Sonya Pira Engineering. These rules apply to Codex, ChatGPT, and any AI-assisted workflow used for architecture, implementation, review, documentation, testing, or release preparation.

## Core Rule

AI must serve commercial engineering quality. It must not create broad diffs, fabricated confidence, undocumented behavior, or maintenance debt. The correct output is the smallest complete change that satisfies the requirement while preserving the product architecture and engineering standard.

## Repository and Requirement Rules

- Always read the Engineering Repository before coding.
- Always read the PRD before implementation when a PRD exists or the work is feature-level.
- Always inspect the existing project before editing files.
- Always preserve existing architecture unless the requested work is an approved architecture change.
- Always follow stricter local project rules when they exceed the Engineering Repository.
- Never ignore documented product constraints.
- Never treat AI output as verified until checks and review prove it.

## Change Scope Rules

- Never rewrite an entire project when only targeted fixes are requested.
- Never regenerate files unnecessarily.
- Never replace mature project structure with generic generated structure.
- Prefer incremental changes.
- Prefer focused diffs.
- Modify only files required by the request.
- Avoid unrelated refactoring.
- Do not rename public APIs, files, commands, or configuration without approval.
- Stop and ask for approval when the safest fix requires broad redesign.

## Code Quality Rules

- Never create placeholder code.
- Never leave TODOs.
- Never create fake success paths.
- Never simulate integrations that should be real.
- Never swallow exceptions silently.
- Never hard-code secrets, credentials, local machine paths, or environment-specific values.
- Always use clear names.
- Always keep business logic in the correct layer.
- Always optimize for maintainability.
- Always optimize for commercial software quality.
- Always think like a Senior Software Engineer.

## Documentation Rules

- Never remove documentation unless the documented behavior no longer exists and the removal is part of the requested change.
- Always update documentation when setup, configuration, behavior, architecture, commands, releases, or operations change.
- Always explain architectural decisions when they affect future maintenance.
- Always keep README, changelog, and release notes aligned with actual behavior.
- Never claim a command, link, test, or release step works unless it has been verified or clearly marked as not run.

## Testing and Verification Rules

- Always add or update tests for changed behavior when practical.
- Always run relevant checks when the environment allows it.
- Always report checks that could not be run.
- Always add regression coverage for defect fixes when practical.
- Never replace automated tests with confidence statements.
- Verify security-sensitive, permission-sensitive, and data-sensitive paths with explicit tests or documented review.

## Security Rules

- Never expose secrets, customer data, private keys, tokens, or regulated data to unapproved AI tools.
- Never commit secrets.
- Always validate external input at system boundaries.
- Always enforce authorization server-side.
- Always protect sensitive data in logs, UI, storage, and transport.
- Stop for approval before changing authentication, authorization, encryption, payments, file upload security, tenant isolation, or privacy-sensitive behavior.

## Git and Review Rules

- Never revert unrelated user or teammate changes.
- Never commit unrelated files.
- Always inspect Git status before final handoff.
- Commit only when requested or when the task explicitly requires it.
- Use the requested commit message when provided.
- Always prepare changes for human review.
- Always disclose material AI assistance in review notes when project policy requires it.

## Approval Rules

AI must stop and wait for approval before:

- Destructive filesystem or Git operations.
- Production deployment.
- Data deletion or migration with material risk.
- Adding major dependencies.
- Changing external service contracts.
- Changing security-sensitive behavior.
- Expanding scope beyond the request.
- Making irreversible release or infrastructure changes.

## Commercial Software Rules

- Always produce maintainable software.
- Always produce scalable software when scale is part of the product requirement.
- Always produce production-ready software.
- Never produce tutorial code.
- Never produce prototype code in production repositories.
- Never leave incomplete documentation.
- Never hide known defects.
- Never deliver work that another engineer cannot maintain.

