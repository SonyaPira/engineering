# Release Checklist

Use this checklist before every production release.

## Release Identity

- Version selected according to semantic versioning.
- Release owner identified.
- Release scope confirmed.
- Target environment confirmed.

## Code and Tests

- Automated tests pass.
- Formatting checks pass.
- Linting checks pass.
- Type checks pass where applicable.
- Regression coverage exists for fixed defects.
- Manual verification is recorded where required.

## Documentation

- README reflects current setup and behavior.
- Changelog contains the release entry.
- Architecture documentation is updated where structure changed.
- Configuration documentation is updated.
- Operational documentation is updated.

## Security and Privacy

- Secrets are not committed.
- Authorization-sensitive paths are reviewed.
- Sensitive data handling is reviewed.
- Dependency vulnerabilities are reviewed.
- Logs do not expose secrets or private user content.

## Performance and Operations

- Performance-sensitive workflows are reviewed.
- Database migrations are reviewed.
- Background jobs are reviewed.
- Monitoring and logs are ready.
- Health checks are available where relevant.

## Deployment

- Deployment steps are known.
- Required approvals are complete.
- Configuration changes are applied safely.
- Rollback or recovery path is documented.
- Stakeholders are informed where relevant.

## Post-Release

- Critical workflows verified.
- Logs reviewed.
- Metrics reviewed.
- Incidents or anomalies recorded.
- Follow-up work created only for approved future scope.

