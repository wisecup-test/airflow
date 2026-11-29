---
version: 2
name: cross-cutting-provider-packages-that-depend-host-e795
description: "packaging.version Adoption for Runtime Framework Version Compatibility: Provider Packages That Depend Host Framework"
metadata:
  actual:
    adr_id: e795b8cd-96de-4868-91a3-28e2d0c2e702
    status: accepted
    candidate_group_id: 98ff548b-218d-4cb0-9e5f-5d9e2512d79d
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# packaging.version Adoption for Runtime Framework Version Compatibility: Provider Packages That Depend Host Framework

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- All provider package initialization modules and extension entry points interfacing with host framework capabilities.
- Internal compatibility modules performing version normalization or runtime environment capability checks.

### Rules

- **R-E795B8CD-001** MUST: Provider packages that depend on host framework runtime capabilities MUST validate host framework compatibility at package initialization using packaging.version parsing abstractions.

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
