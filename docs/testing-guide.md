# Testing Guide

This guide defines the testing standard for Sonya Pira software projects. Tests exist to protect product behavior, support refactoring, and reduce release risk.

## Testing Philosophy

Tests should verify behavior that matters to users, the business, and operations. Good tests are clear, deterministic, fast enough to run regularly, and specific enough to diagnose failures.

Testing must cover:

- Expected behavior.
- Edge cases.
- Failure cases.
- Security-sensitive paths.
- Regression defects.
- Critical workflows.

## Unit Tests

Unit tests verify isolated logic.

Use unit tests for:

- Domain rules.
- Validation.
- Calculations.
- Formatting.
- State transitions.
- Permission decisions.
- Error handling branches.

Unit tests should not require external services, databases, network calls, or real file systems unless the file system is the unit under test.

## Integration Tests

Integration tests verify that components work together.

Use integration tests for:

- Database repositories.
- API route wiring.
- Authentication flows.
- External service adapters with controlled test doubles.
- File storage behavior.
- Background job execution.
- Configuration loading.

Integration tests should use realistic boundaries without depending on unstable external systems.

## Regression Tests

Every defect fix should include a regression test when practical. The test must fail before the fix and pass after the fix.

Regression tests prevent the same defect from returning and document the behavior that caused the issue.

## Manual Testing

Manual testing is acceptable for workflows that are hard to automate, such as visual review, device-specific behavior, or third-party console workflows.

Manual testing must be recorded with:

- Environment.
- Steps performed.
- Expected result.
- Actual result.
- Evidence where practical.
- Known residual risk.

Manual testing does not replace automated tests for core business behavior.

## Acceptance Testing

Acceptance testing verifies that the delivered feature satisfies product requirements.

Acceptance criteria must be:

- Observable.
- Testable.
- Written from the user or business perspective.
- Linked to the requirement when possible.

## Test Data

Test data must be intentional.

- Use factories or fixtures for repeated setup.
- Keep test data minimal but realistic.
- Avoid production personal data.
- Name test cases by behavior.
- Keep time-dependent tests deterministic.

## Release Checklist

Before release:

- Unit tests pass.
- Integration tests pass.
- Critical manual checks are complete.
- Regression tests are added for fixed defects.
- Changelog is updated.
- Configuration is validated.
- Migration plan is reviewed.
- Rollback or recovery plan is documented where relevant.

## Continuous Integration

Continuous integration must run the checks required to protect the main branch. At minimum, projects should run formatting, linting, type checking where applicable, tests, and security checks appropriate to the stack.

