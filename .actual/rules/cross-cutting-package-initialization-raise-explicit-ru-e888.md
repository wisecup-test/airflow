---
version: 2
name: cross-cutting-package-initialization-raise-explicit-ru-e888
description: "packaging.version Runtime Compatibility Verification: Package Initialization Raise Explicit Runtime Exception"
metadata:
  actual:
    adr_id: e888488a-75a1-49db-bf90-5b089ddd1768
    status: accepted
    candidate_group_id: 7920c189-12b0-4da1-a384-d35dc195d1d1
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# packaging.version Runtime Compatibility Verification: Package Initialization Raise Explicit Runtime Exception

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Provider packages and integration modules requiring minimum host platform version prerequisites.
- Compatibility helper modules responsible for abstracting platform contract differences.

### Rules

- **R-E888488A-001** MUST: Package initialization MUST raise an explicit runtime exception when the resolved host platform version does not satisfy the declared minimum version constraint.

### Verify

- Discover and run the project static analysis and linting scripts to verify compliance with compatibility verification rules.
- Discover and run the project test execution runner targeting package initialization and version compatibility test suites.

**Accept when:**

- Module initialization completes cleanly when running against a supported host environment.
- Module initialization raises a runtime exception when the parsed host version is below the declared threshold.
- Project test suites for compatibility and package initialization pass without regression.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing initialization tests under supported and unsupported simulated environments.
- Verified by: Automated static analysis checks verifying compliance with compatibility verification rules across provider initialization modules.
- Verified by: Peer review on pull requests touching package initialization and compatibility modules.
- Violation handling: Pull requests introducing unparsed or unverified host platform interactions will fail CI verification.
- Violation handling: Unauthorized bypass of initialization guards blocks release packaging and distribution.
- Exception process: Exceptions must be submitted via architectural review with documented justification for bypassing initialization version guards.
- Exception process: Temporary exemptions must specify an expiration milestone or release cycle.
</enforcement>
