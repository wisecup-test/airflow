---
version: 2
name: cross-cutting-operator-sensor-transfer-macro-component-8979
description: "Centralized Hook Abstraction via airflow.providers.apache.hive.hooks.hive: Operator Sensor Transfer Macro Components Interacting"
metadata:
  actual:
    adr_id: 8979c5ab-4f4d-410e-8d68-b51d82cb4df8
    status: accepted
    candidate_group_id: 5389717b-b2e6-442f-8fbb-9e27a8978796
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Centralized Hook Abstraction via airflow.providers.apache.hive.hooks.hive: Operator Sensor Transfer Macro Components Interacting

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Components within the Apache Hive provider including sensors, operators, transfers, and macros interacting with Hive metastore, HiveServer2, or Hive CLI.
- Implementations requiring external connectivity, partition validation, data extraction, or table lifecycle management for Apache Hive.

### Rules

- **R-8979C5AB-001** MUST: All operator, sensor, transfer, and macro components interacting with Apache Hive MUST mediate external service access exclusively through the airflow.providers.apache.hive.hooks.hive module rather than communicating directly with external services.

### Verify

- Discover and run the project test runner for unit test suites validating Hive hook and operator implementations.
- Discover and run the project static analysis and linting tools to verify that all Hive integrations import from the designated hook module.

**Accept when:**

- All unit tests exercising Hive hook connections, partition checking, and transfer operations pass without errors.
- Static analysis confirms zero direct Thrift, subprocess, or external driver instantiations outside the designated hook module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test validation suites confirming mock and live hook interactions.
- Verified by: Automated static analysis and code review checks verifying import constraints across provider packages.
- Violation handling: Pull requests introducing direct client instantiations or bypassing hook abstractions are blocked until refactored.
- Violation handling: Static analysis warnings flag unauthorized direct external network or client calls.
- Exception process: Exceptions require documented architectural approval demonstrating that hook abstractions cannot support the required protocol capability.
</enforcement>
