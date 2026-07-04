# Performance Guide

This guide defines performance standards for Sonya Pira software projects.

## Performance Philosophy

Performance is a product quality. Slow software damages trust, supportability, and conversion. Teams should design for reasonable performance from the start and optimize based on measurement.

## Requirements

Performance-sensitive workflows must define:

- Expected user volume.
- Expected data volume.
- Response time target.
- Throughput target where relevant.
- Resource constraints.
- Degradation behavior under load.

## Measurement

Measure before complex optimization. Use:

- Application logs.
- Metrics.
- Profilers.
- Database query analysis.
- Browser performance tools.
- Load tests where appropriate.

Optimization without measurement often creates complexity without solving the real bottleneck.

## Backend Performance

Backend services must avoid:

- Unbounded queries.
- N+1 database access.
- Missing indexes on critical filters.
- Blocking external calls on hot paths.
- Large synchronous jobs in request paths.
- Excessive serialization.
- Repeated expensive calculations.

Use pagination, batching, caching, background jobs, and indexes where appropriate.

## Frontend Performance

Frontend applications must avoid:

- Large unnecessary bundles.
- Unoptimized images.
- Blocking rendering with heavy work.
- Excessive re-rendering.
- Layout shift during loading.
- Repeated network calls for the same data.

Use lazy loading, stable layout constraints, asset optimization, and measured rendering improvements.

## Caching

Caching must be deliberate.

Define:

- What is cached.
- Cache key.
- Expiration.
- Invalidation behavior.
- Staleness tolerance.
- Security implications.

Do not cache sensitive data without clear access boundaries.

## Database Performance

Database design must consider:

- Query patterns.
- Indexes.
- Constraints.
- Migration cost.
- Data growth.
- Locking behavior.
- Backup and restore needs.

Slow queries must be investigated with real query plans.

## Performance Review

Reviewers should ask:

- Is the critical path bounded?
- Are data loads paginated?
- Are external calls minimized?
- Are large assets optimized?
- Are expensive operations moved out of request paths?
- Is the performance risk measured or documented?

