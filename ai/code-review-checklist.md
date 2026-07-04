# Code Review Checklist

This checklist defines the official Sonya Pira Engineering review standard for AI-assisted and human-written software changes. Reviewers must prioritize product risk, user impact, maintainability, and release safety.

## Severity Classification

Use severity to communicate urgency and merge risk.

### Critical

Critical findings block merge or release. They include issues that can cause security compromise, data loss, incorrect financial or business-critical behavior, production outage, privacy violation, unrecoverable migration failure, or a major break in required functionality.

### Major

Major findings should block merge unless an accountable owner explicitly accepts the risk. They include incorrect edge-case behavior, weak architecture boundaries, missing tests for important behavior, incomplete error handling, performance risk on critical paths, incomplete documentation for changed behavior, or release process gaps.

### Minor

Minor findings improve maintainability, clarity, consistency, or polish. They include naming improvements, small documentation corrections, local code simplification, minor UI inconsistencies, or non-blocking test improvements.

## Architecture

Reviewers must verify:

- Business logic remains isolated from UI, controllers, persistence, and external adapters.
- Dependencies point in the approved direction.
- The change fits existing module boundaries.
- New abstractions solve real complexity.
- Public interfaces remain stable or include migration guidance.
- Data model changes preserve integrity and ownership.
- Multi-tenant or permission-sensitive behavior is enforced server-side.

## Code Quality

Reviewers must verify:

- The implementation is focused on the requested behavior.
- Functions and classes are cohesive.
- Control flow is understandable.
- Side effects are explicit.
- Dead code is removed.
- Generated code has been read and adapted to repository conventions.
- There are no fake implementations, simulated success paths, or unfinished-work markers.

## Naming

Reviewers must verify:

- Repository, branch, file, class, function, variable, and constant names follow the naming convention.
- Names describe business intent.
- Abbreviations are standard in the domain.
- Boolean names read clearly.
- Generic names are avoided unless the local context makes them precise.

## Documentation

Reviewers must verify:

- README changes match current setup and behavior.
- Architecture documentation is updated when boundaries or data flow change.
- Configuration documentation includes new environment variables and defaults.
- Changelog entries describe meaningful user, operational, security, or migration impact.
- Public APIs, commands, and workflows are documented.
- Internal links resolve.

## Testing

Reviewers must verify:

- Unit tests cover business rules and validation.
- Integration tests cover framework, database, service, or API boundaries.
- Regression tests cover fixed defects.
- Security-sensitive paths include allowed and denied tests.
- Migration tests protect data changes.
- UI workflows include manual or automated verification where appropriate.
- Test names describe behavior.
- Test data is safe and deterministic.

## Security

Reviewers must verify:

- Secrets are not committed.
- Authentication and authorization are enforced at server-side boundaries.
- Object-level access checks exist where needed.
- Input validation occurs at external boundaries.
- Sensitive data is protected in storage, transit, logs, and UI.
- New dependencies are reviewed for security and license risk.
- Session, cookie, CORS, and file upload behavior use secure defaults where relevant.
- AI prompts or outputs did not expose sensitive data.

## Performance

Reviewers must verify:

- Critical paths are bounded.
- Collection endpoints paginate or otherwise limit data volume.
- Database queries avoid obvious N+1 behavior.
- Indexing or query strategy is considered for new access patterns.
- Heavy work is moved out of request or UI render paths when needed.
- Frontend assets and rendering behavior are reasonable for supported devices.
- Performance risk is measured, tested, or documented.

## Logging

Reviewers must verify:

- Operationally important events are logged.
- Errors include enough context for diagnosis.
- Logs do not expose secrets or private user data.
- Correlation identifiers are preserved where available.
- Log volume is controlled on high-frequency paths.

## Error Handling

Reviewers must verify:

- Expected failure modes are handled explicitly.
- User-facing errors are understandable and safe.
- Low-level errors are translated at the correct boundary.
- Retry behavior is safe for idempotency.
- Permission and configuration failures fail closed.
- Cleanup occurs when partial work fails.

## UI/UX

Reviewers must verify:

- The primary workflow is clear.
- Empty, loading, error, success, and permission states exist.
- Buttons, forms, dialogs, notifications, and navigation are consistent.
- Text fits its container on supported viewports.
- Visual changes match the product's design direction.
- Screenshots or recordings are provided for visible UI changes.

## Accessibility

Reviewers must verify:

- Interactive controls have accessible names.
- Inputs have labels.
- Keyboard navigation works.
- Focus states are visible.
- Color is not the only signal.
- Contrast is sufficient.
- Motion respects reduced-motion preferences where applicable.
- Error messages are associated with the relevant fields.

## Release Readiness

Reviewers must verify:

- Versioning impact is understood.
- Changelog is updated when required.
- Release checklist is complete for production releases.
- Migration and rollback or forward recovery plans exist where needed.
- Deployment and configuration changes are documented.
- Post-release verification steps are defined.

## Commercial Readiness

Reviewers must verify:

- The feature is complete for the requested workflow.
- There are no temporary shortcuts in production paths.
- The implementation is supportable by someone other than the author.
- Logs, errors, documentation, and tests support future maintenance.
- The work does not create avoidable operational burden.

## Definition of Done

The change is done only when:

- Requirements and acceptance criteria are satisfied.
- Architecture is preserved.
- Tests pass.
- Documentation is complete.
- Changelog is updated when required.
- Security, performance, accessibility, and release risks are addressed.
- Human review is complete.
- Remaining risks are explicit and accepted.

