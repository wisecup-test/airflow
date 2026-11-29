---
version: 2
name: cross-cutting-hiveoperator-implementations-provide-dry-a9a9
description: "Hive CLI and Beeline Execution Abstraction via Paired Operator and Hook Architecture: Hiveoperator Implementations Provide Dry Run Capabilities"
metadata:
  actual:
    adr_id: a9a9495f-fc1f-4df0-ab9b-b8de460b27e8
    status: accepted
    candidate_group_id: f1a79f03-c471-42cf-a288-95fe709017fe
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Hive CLI and Beeline Execution Abstraction via Paired Operator and Hook Architecture: Hiveoperator Implementations Provide Dry Run Capabilities

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Workflow operators and hooks orchestrating Apache Hive query execution or data loading.
- Integrations interacting with Hive CLI or Beeline external command-line interfaces.

### Rules

- **R-A9A9495F-001** SHOULD: HiveOperator implementations SHOULD provide dry-run capabilities that utilize HiveCliHook test execution pathways to validate query syntax without committing state mutations.

### Verify

- Discover and run the repository static analysis and linting test suites to verify operator and hook type compliance.
- Discover and execute the provider integration and unit test suites covering Hive operator and hook workflows.

**Accept when:**

- All discovered unit and integration tests for HiveOperator and HiveCliHook pass without errors.
- Static verification confirms all CLI command constructions enforce schema sanitization and subprocess resource cleanup.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating operator execution, parameter rendering, and hook subprocess invocation.
- Verified by: Peer code review verifying adherence to the operator-hook separation pattern for data processing integrations.
- Violation handling: Pull requests introducing direct subprocess execution or unvalidated CLI parameter construction within operators will be blocked.
- Violation handling: Violations discovered in existing workflows must be refactored to route execution through the appropriate hook abstraction.
- Exception process: Submit an architectural exception request detailing why the standard paired operator and hook abstraction cannot satisfy specific cluster connection requirements.
- Exception process: Exceptions must receive approval from the data platform engineering lead and document compensating security controls.
</enforcement>
