# Prompt Writing Guide

This guide defines how Sonya Pira Engineering writes prompts for AI-assisted software development. A strong prompt gives the AI enough context to make safe engineering decisions while preserving human control over scope, quality, and release risk.

## Prompt Structure

Use a structured prompt when requesting architecture, implementation, review, or release work.

A production-quality prompt should include:

- Role: the engineering role the AI should assume.
- Goal: the outcome the work must achieve.
- Context: repository, product, user, architecture, and current state.
- Requirements: functional and non-functional expectations.
- Constraints: files, frameworks, patterns, security rules, and scope limits.
- Verification: tests, checks, review standards, or manual validation required.
- Output: the exact deliverable expected.

The prompt should be specific enough that two engineers would interpret it the same way.

## Context Management

AI tools perform better when context is explicit and current. Provide:

- Repository name and purpose.
- Relevant PRD or issue.
- Current architecture.
- Existing conventions to preserve.
- Known constraints.
- Previous decisions.
- Failing tests or error output.
- Files that must not be changed.

Avoid loading irrelevant history. Too much unrelated context can produce broad or unfocused changes.

## Writing Clear Requirements

Requirements must describe observable behavior. Use direct language:

- Who uses the feature.
- What action they perform.
- What the system must do.
- What happens on success.
- What happens on failure.
- What must be logged, tested, or documented.

Do not rely on vague wording such as "make it better", "clean it up", "modernize it", or "fix everything" unless you also define what better means.

## Defining Constraints

Constraints keep AI work safe and focused. Useful constraints include:

- Do not rewrite the entire project.
- Preserve existing architecture.
- Modify only specific files or modules.
- Keep public API compatibility.
- Do not add dependencies without approval.
- Do not change database schema without migration review.
- Do not change UI visual direction beyond the requested workflow.
- Update documentation only where behavior changes.
- Commit only when explicitly requested.

Constraints should be strict when the repository is mature or production-facing.

## Avoiding Ambiguous Prompts

Ambiguous prompts cause broad diffs, invented behavior, and hidden risk. Avoid prompts that do not define scope, expected behavior, or verification.

Before sending a prompt, check:

- Is the desired outcome clear?
- Are acceptance criteria included?
- Are out-of-scope areas stated?
- Is the source of truth identified?
- Are tests or checks defined?
- Are security and data concerns included?

If the answer is no, clarify the prompt before implementation.

## How to Request Architecture

Architecture prompts should ask for decisions, tradeoffs, boundaries, and risk.

Good architecture prompts include:

- Product purpose.
- Expected users and workflows.
- Data ownership.
- Integration boundaries.
- Security and privacy needs.
- Scale assumptions.
- Technology constraints.
- Existing repository standards.
- Decision format expected.

Architecture review should not ask AI to produce code first. It should ask for a clear design that can be reviewed before implementation.

## How to Request Implementation

Implementation prompts should provide the PRD, affected area, constraints, and verification expectations.

A good implementation prompt states:

- Read the repository first.
- Preserve existing patterns.
- Implement only the requested behavior.
- Add or update tests.
- Update documentation if behavior changes.
- Do not create placeholders or unfinished-work markers.
- Report changed files and verification performed.

Implementation prompts should avoid asking for unrelated cleanup unless cleanup is necessary to deliver the behavior safely.

## How to Request Reviews

Review prompts should ask AI to behave like a reviewer, not a builder. The prompt should request findings ordered by severity and grounded in files, lines, behavior, and risk.

A strong review prompt includes:

- Review scope.
- Standards to apply.
- Specific risks to inspect.
- Whether fixes should be applied or only reported.
- Required severity classification.
- Expected output format.

Reviews should focus on correctness, maintainability, security, performance, tests, documentation, accessibility, and release readiness.

## Examples of Good Prompts

Good prompt for implementation:

```text
You are working in the existing billing-service repository. Read the PRD at docs/prd/invoice-export.md and preserve the current clean architecture structure. Implement CSV invoice export for approved invoices only. Do not change authentication or billing calculation logic. Add unit tests for export formatting and integration tests for the API endpoint. Update README configuration only if a new setting is introduced. Stop for approval before adding dependencies or changing the database schema.
```

Good prompt for review:

```text
Review this pull request as a Principal Software Architect. Focus on architecture boundaries, authorization, data integrity, tests, and release readiness. Do not modify files. Report findings by severity as Critical, Major, or Minor, with file and line references. If no issues exist, state the remaining residual risk.
```

Good prompt for architecture:

```text
Design the architecture for a tenant-aware reporting module inside the existing analytics product. Apply the Sonya Pira engineering repository standards. Include domain boundaries, application services, persistence responsibilities, authorization model, performance risks, migration strategy, and testing strategy. Do not write implementation code yet.
```

## Examples of Bad Prompts

Bad prompt:

```text
Make the app better.
```

Why it is bad: it does not define user value, scope, constraints, acceptance criteria, or verification.

Bad prompt:

```text
Rewrite the project using a cleaner architecture.
```

Why it is bad: it invites unnecessary regeneration, breaks existing behavior, and does not identify the specific architectural problem.

Bad prompt:

```text
Fix the security.
```

Why it is bad: it does not identify the threat, affected feature, expected control, test requirement, or release urgency.

Bad prompt:

```text
Add whatever tests you think are needed.
```

Why it is bad: it does not define risk areas, acceptance criteria, regression coverage, or required test levels.

## Prompt Review Checklist

Before sending a prompt, verify:

- The source of truth is identified.
- The scope is bounded.
- Constraints are explicit.
- Acceptance criteria are testable.
- Security, privacy, performance, and accessibility expectations are included when relevant.
- The expected output is clear.
- The prompt tells Codex when to stop and ask for approval.

