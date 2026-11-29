---
version: 2
name: cross-cutting-provider-packages-requiring-cross-versio-e064
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Packages Requiring Cross Version Compatibility"
metadata:
  actual:
    adr_id: e0642eb3-1b85-4754-954c-b8afce10cdac
    status: accepted
    candidate_group_id: b6304bd4-a413-4672-a3a2-bce390997392
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Packages Requiring Cross Version Compatibility

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Airflow provider modules implementing hooks, operators, and sensors that declare dependencies on optional provider packages.
- Provider components requiring cross-version compatibility shims and standardized exception contracts.

### Rules

- **R-E0642EB3-001** MUST: All provider packages requiring cross-version compatibility or standard exception interfaces MUST adopt airflow.providers.common.compat.sdk rather than importing private or deprecated framework internals.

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
