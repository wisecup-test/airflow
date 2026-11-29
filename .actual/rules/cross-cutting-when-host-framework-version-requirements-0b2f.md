---
version: 2
name: cross-cutting-when-host-framework-version-requirements-0b2f
description: "packaging.version Adoption for Runtime Framework Version Compatibility: When Host Framework Version Requirements Are"
metadata:
  actual:
    adr_id: 0b2f3da5-9b0c-4d1e-a69c-10e755768c5f
    status: accepted
    candidate_group_id: 98ff548b-218d-4cb0-9e5f-5d9e2512d79d
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# packaging.version Adoption for Runtime Framework Version Compatibility: When Host Framework Version Requirements Are

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- All provider package initialization modules and extension entry points interfacing with host framework capabilities.
- Internal compatibility modules performing version normalization or runtime environment capability checks.

### Rules

- **R-0B2F3DA5-001** MUST: When host framework version requirements are not satisfied, package initialization MUST immediately raise a runtime error with an informative diagnostic message rather than failing silently or deferring failures to invocation time.

### Verify

- Discover the repository test runner from the project manifest and execute the test suite governing provider compatibility and initialization.
- Discover the static analysis and linting configuration from the repository root and verify that all provider packages conform to version checking standards.

**Accept when:**

- All provider package initialization test cases pass against both compatible and intentionally incompatible mocked host framework environments.
- Static analysis tools report zero violations regarding unauthorized version parsing or manual string splitting across provider modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites running across multi-version matrix environments in continuous integration.
- Verified by: Peer review verification ensuring all new provider packages implement packaging.version compatibility checks at module entry points.
- Violation handling: Continuous integration builds fail when version validation tests do not pass or when incompatible host versions do not raise expected runtime errors.
- Violation handling: Pull requests missing standardized version compatibility assertions are blocked during code review.
- Exception process: Exceptions for provider packages requiring alternate compatibility handling must submit an architectural review request documented in the package repository issue tracker.
</enforcement>
