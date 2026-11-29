---
version: 2
name: cross-cutting-components-performing-partition-inspecti-a775
description: "Centralized Hook Abstraction via airflow.providers.apache.hive.hooks.hive: Components Performing Partition Inspection Metastore Metadata"
metadata:
  actual:
    adr_id: a7751c93-7118-4824-a9c0-d8a4fe940dcd
    status: accepted
    candidate_group_id: 5389717b-b2e6-442f-8fbb-9e27a8978796
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Centralized Hook Abstraction via airflow.providers.apache.hive.hooks.hive: Components Performing Partition Inspection Metastore Metadata

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Components within the Apache Hive provider including sensors, operators, transfers, and macros interacting with Hive metastore, HiveServer2, or Hive CLI.
- Implementations requiring external connectivity, partition validation, data extraction, or table lifecycle management for Apache Hive.

### Rules

- **R-A7751C93-001** MUST: Components performing partition inspection or metastore metadata retrieval MUST instantiate HiveMetastoreHook and delegate operations through check_for_partition, check_for_named_partition, or metastore query methods.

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
