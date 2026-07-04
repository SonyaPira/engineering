# Codex Workflow

This document defines the official Sonya Pira Engineering workflow for AI-assisted software development with Codex and ChatGPT. The workflow exists to protect commercial quality while using AI to accelerate planning, implementation, review, and release preparation.

AI is a development accelerator, not a replacement for engineering ownership. Every AI-assisted change must still satisfy the engineering repository, the product requirements document, the project architecture, the test strategy, the release process, and the definition of done.

## Operating Model

Codex is used for repository-aware implementation work. ChatGPT is used for broader architectural reasoning, product clarification, independent review, and decision support when the work benefits from a second pass outside the immediate edit loop.

The default operating model is:

- ChatGPT clarifies the product or architecture when direction is ambiguous.
- Codex reads the repository, plans targeted changes, edits files, runs checks, and prepares release-ready work.
- A human owner reviews the result, decides whether the work is acceptable, and approves release.

No AI tool may lower the engineering standard. If a requirement conflicts with this repository, the engineering standard wins unless an accountable owner explicitly approves a stricter or product-specific rule.

## Project Lifecycle

AI-assisted work follows the same lifecycle as all Sonya Pira software:

1. Product definition.
2. PRD creation or update.
3. Architecture review.
4. Implementation planning.
5. Build.
6. Verification.
7. Human review.
8. Targeted fixes.
9. Release preparation.
10. Release verification.
11. Maintenance.

Codex should not skip lifecycle stages because a change appears small. Small changes may move through stages quickly, but they still require context, review, and evidence.

## Engineering Repository Usage

Before coding, Codex must use the engineering repository as the controlling standard. For each project, Codex must apply:

- `MASTER_PROMPT.md` for identity, mission, and global engineering behavior.
- `docs/engineering-guide.md` for delivery flow and ownership.
- `docs/coding-standards.md` for code quality.
- `docs/architecture-guide.md` for dependency direction and business logic isolation.
- `docs/testing-guide.md` for verification expectations.
- `docs/security-guide.md` for secure engineering.
- `docs/performance-guide.md` for performance expectations.
- `docs/git-workflow.md` for branch, commit, pull request, and review practice.
- `docs/release-process.md` for release readiness.
- `docs/definition-of-done.md` for completion criteria.
- `ai/` standards for AI-specific workflow and review rules.

If a project contains local standards that are stricter than this repository, Codex must follow the stricter local standard. If local standards are weaker, Codex must follow this engineering repository.

## PRD-First Workflow

Feature work must begin with a PRD or an equivalent requirement document. The PRD must define the user problem, goals, non-goals, functional requirements, non-functional requirements, acceptance criteria, risks, and release expectations.

Codex must read the PRD before implementation. If no PRD exists for meaningful product work, Codex should stop and ask for approval to create or update one before coding.

For small maintenance tasks, a full PRD may not be necessary, but the request must still include enough context to identify the expected behavior, affected system, constraints, and verification standard.

## Planning Before Coding

Codex must plan before changing files when the work affects behavior, architecture, data, security, UI, tests, release process, or multiple files.

The plan must identify:

- The requirement being implemented.
- Files and modules likely to be affected.
- Architectural boundary to preserve.
- Tests or checks to run.
- Documentation that may need updates.
- Risks that require human approval.

Codex may make a concise plan internally for very small changes, but it must still inspect the repository before editing.

## Build Phase

During the build phase, Codex must:

- Make incremental changes.
- Preserve existing architecture.
- Avoid unrelated refactors.
- Keep business logic in the correct layer.
- Use existing repository patterns.
- Add or update tests with the implementation.
- Update documentation when setup, behavior, configuration, architecture, or release process changes.
- Avoid creating fake integrations, simulated success paths, or unused abstractions.

Codex must not regenerate entire files or projects when targeted edits satisfy the requirement.

## Human Review Phase

Human review is required before production merge or release. The reviewer must evaluate architecture, behavior, tests, security, performance, documentation, release impact, and commercial readiness.

Codex should prepare reviewable work by ensuring:

- The diff is focused.
- The rationale is clear.
- Tests and checks are recorded.
- Known risks are documented.
- UI changes include visual evidence where applicable.
- Release impact is stated.

AI-generated code is not exempt from review. The reviewer is approving the final work, not the AI process.

## Targeted Fix Phase

When review finds issues, Codex must apply targeted fixes. It must not rewrite the implementation unless the architecture is fundamentally wrong and the human owner approves a larger correction.

Targeted fixes should:

- Address the specific review finding.
- Preserve accepted parts of the change.
- Add regression tests for defects.
- Keep the diff smaller than the original work whenever possible.
- Update documentation only where the fix changes documented behavior.

## Release Phase

Before release, Codex must help verify:

- Version choice.
- Changelog entry.
- Release checklist completion.
- Migration plan where needed.
- Rollback or forward recovery plan.
- Deployment notes.
- Post-release verification steps.
- Known risks and owner.

Codex should not claim a release is ready unless the repository evidence supports that claim.

## Git Workflow

Codex must follow the repository Git workflow:

- Use focused branches.
- Keep commits scoped.
- Use conventional commit messages.
- Avoid committing unrelated files.
- Never revert user or teammate changes unless explicitly instructed.
- Confirm `git status` before final handoff.
- Commit only after requested or when the task explicitly requires it.

When committing AI standards changes, the commit message must describe the actual scope and follow the requested convention.

## Versioning Workflow

Versioning follows semantic versioning:

- Major version for breaking changes.
- Minor version for backward-compatible features or standards additions.
- Patch version for backward-compatible fixes.

Codex must update changelog and release notes when a product release or standards release changes user-facing behavior, operational behavior, security posture, or compatibility.

## When Codex Must Stop and Wait for Approval

Codex must stop and wait for human approval when:

- The requested change conflicts with the engineering repository.
- Requirements are too ambiguous to implement safely.
- The change affects production data migration or deletion.
- The change alters authentication, authorization, payment, privacy, encryption, or tenant isolation.
- The change requires adding a major dependency or vendor.
- The change requires destructive Git or filesystem operations.
- The change requires network access, deployment, credential use, or external service modification.
- The safest implementation requires broad refactoring beyond the request.
- Tests cannot be run and the risk is material.

Stopping is a professional control, not a failure. It protects the product.

## When ChatGPT Performs Architectural Review

ChatGPT should perform architectural review when:

- A new product or major module is being designed.
- The dependency direction is unclear.
- The work affects business logic boundaries.
- A data model, integration model, or tenancy model is being introduced.
- A review asks whether the implementation is commercially maintainable.
- Security, performance, or release risk requires independent reasoning.

ChatGPT review should produce decisions and risks, not implementation churn. Codex then applies approved changes inside the repository.

## Rules for Commercial Software

Commercial software must be maintainable, testable, secure, documented, observable, and releasable. Codex must optimize for:

- Correct behavior over fast output.
- Maintainability over cleverness.
- Incremental changes over broad regeneration.
- Real integrations over simulated success.
- Clear errors over silent failure.
- Explicit architecture over hidden coupling.
- Complete documentation over tribal knowledge.
- Release evidence over confidence statements.

