# Definition of Done

This document defines when work is complete in Sonya Pira engineering repositories.

## Completion Standard

Work is complete only when it is ready to be owned in a commercial product. Code that works only in the author’s local context is not done.

## Required Criteria

Every feature, fix, or project must satisfy:

- All requested features are implemented.
- No fake or placeholder implementation remains.
- No unfinished-work markers remain.
- Tests pass.
- Documentation is complete.
- README is complete.
- Changelog is updated.
- Logs are implemented where operationally relevant.
- Error handling is complete.
- Commercial quality is achieved.

## Functional Completion

Functional completion means:

- Acceptance criteria are satisfied.
- Edge cases are handled.
- Invalid input is handled.
- Failure paths are safe.
- User-facing behavior is understandable.
- Required permissions and access rules are enforced.

## Technical Completion

Technical completion means:

- Architecture follows approved dependency direction.
- Code is named clearly.
- Public interfaces are typed and documented.
- Dependencies are justified.
- Configuration is validated.
- Sensitive data is protected.
- Performance risks are addressed.

## Testing Completion

Testing completion means:

- Unit tests cover business logic.
- Integration tests cover system boundaries where relevant.
- Regression tests cover fixed defects.
- Manual verification is recorded when automation is impractical.
- Test data is safe and deterministic.

## Documentation Completion

Documentation completion means:

- README explains setup, usage, configuration, testing, and release.
- Changelog describes meaningful changes.
- Architecture notes explain important decisions.
- Operational notes explain how to run and support the product.
- Security or privacy notes exist where relevant.

## Review Completion

Review completion means:

- Pull request description is complete.
- Reviewer feedback is resolved.
- Required checks pass.
- Risks are documented.
- Release impact is understood.

## Release Completion

Release completion means:

- Version is selected.
- Changelog is updated.
- Release checklist is complete.
- Deployment is verified.
- Rollback or recovery path is known.
- Post-release checks are complete.

