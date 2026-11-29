---
version: 2
name: cross-cutting-hooks-sensors-interacting-optional-provi-45d9
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Hooks Sensors Interacting Optional Providers Isolate"
metadata:
  actual:
    adr_id: 45d9c30f-7356-4bc4-9b94-a99f9a45c1e2
    status: accepted
    candidate_group_id: b6304bd4-a413-4672-a3a2-bce390997392
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Hooks Sensors Interacting Optional Providers Isolate

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Airflow provider modules implementing hooks, operators, and sensors that declare dependencies on optional provider packages.
- Provider components requiring cross-version compatibility shims and standardized exception contracts.

### Rules

- **R-45D9C30F-001** SHOULD: Hooks and sensors interacting with optional providers SHOULD isolate optional provider imports to runtime access paths to avoid module import-time failures.

### Verify

- Discover the project test runner configuration and execute the test suite covering provider hooks and sensors to verify compatibility error paths.
- Discover the project static analysis configuration and run code verification checks across provider packages to ensure no direct deprecated core imports exist.

**Accept when:**

- All provider hook and sensor tests pass, including test cases validating that optional dependency imports raise AirflowOptionalProviderFeatureException when absent.
- Static analysis checks pass without flagging any forbidden direct imports of framework-internal compatibility utilities.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines executing test suites and static analysis rules.
- Verified by: Peer code review verifying that all optional dependency imports adhere to the compatibility SDK pattern.
- Violation handling: Continuous integration failures blocking pull request merges when forbidden direct imports or improper exception handling are detected.
- Violation handling: Review rejection requiring refactoring to adopt the shared compatibility SDK interfaces.
- Exception process: Proposed exceptions must be submitted with architectural rationale and approved by the core provider maintainers.
</enforcement>
