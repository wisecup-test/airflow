---
version: 2
name: cross-cutting-provider-components-not-directly-import-41da
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Components Not Directly Import Catch"
metadata:
  actual:
    adr_id: 41da4136-454d-4671-afb1-c59a2bf401fd
    status: accepted
    candidate_group_id: b6304bd4-a413-4672-a3a2-bce390997392
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Provider Components Not Directly Import Catch

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Airflow provider modules implementing hooks, operators, and sensors that declare dependencies on optional provider packages.
- Provider components requiring cross-version compatibility shims and standardized exception contracts.

### Rules

- **R-41DA4136-001** MUST_NOT: Provider components MUST NOT directly import or catch raw framework-internal compatibility exceptions when an abstraction is provided by airflow.providers.common.compat.sdk.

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
