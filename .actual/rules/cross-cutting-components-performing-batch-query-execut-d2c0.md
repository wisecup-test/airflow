---
version: 2
name: cross-cutting-components-performing-batch-query-execut-d2c0
description: "Encapsulation of Apache Hive Protocol Communication via airflow.providers.apache.hive.hooks.hive: Components Performing Batch Query Execution Data"
metadata:
  actual:
    adr_id: d2c01050-f8b3-48bb-8fc3-32f0f9e6fc33
    status: accepted
    candidate_group_id: 43d6ad2f-37bd-46f3-9a76-9691b449b227
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Encapsulation of Apache Hive Protocol Communication via airflow.providers.apache.hive.hooks.hive: Components Performing Batch Query Execution Data

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, and transfer components within the Apache Hive integration package.
- Tasks coordinating metadata checks or data movement involving Apache Hive infrastructure.

### Rules

- **R-D2C01050-001** MUST: Components performing batch query execution, data extraction, or cursor operations against HiveServer2 MUST instantiate HiveServer2Hook.

### Verify

- Discover the project test runner and execute the provider test suite covering operators, sensors, and transfers.
- Discover and run the static analysis and type checking utilities defined in the repository configuration to ensure adherence to hook interface contracts.

**Accept when:**

- All automated tests for Hive operators, sensors, and transfers pass successfully without direct client socket instantiation.
- Static type analysis confirms that all external Hive operations route through HiveMetastoreHook, HiveServer2Hook, or HiveCliHook.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing unit and integration test suites.
- Verified by: Static analysis and import linters verifying that provider operators import protocol clients only through designated hook modules.
- Verified by: Peer code review for all new operators, sensors, and transfer implementations.
- Violation handling: Pull requests containing direct client connections or bypassing hook abstractions will be blocked by automated checks and review gates.
- Violation handling: Violating code must be refactored to encapsulate client communication within appropriate hook classes.
- Exception process: Exceptions must be requested via an architectural review issue documenting the functional limitation of existing hooks and the specific query performance justification.
- Exception process: Approved exceptions require explicit documentation directly in the component definition explaining the bypass rationale.
</enforcement>
