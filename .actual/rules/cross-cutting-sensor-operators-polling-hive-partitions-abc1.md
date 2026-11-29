---
version: 2
name: cross-cutting-sensor-operators-polling-hive-partitions-abc1
description: "Apache Hive Provider Hook and Operator Abstraction Architecture: Sensor Operators Polling Hive Partitions Utilize"
metadata:
  actual:
    adr_id: abc1f447-3f48-4779-9302-1f0e8b8ecd17
    status: accepted
    candidate_group_id: 79739e37-7c09-4235-854d-30c21dc8c405
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Hook and Operator Abstraction Architecture: Sensor Operators Polling Hive Partitions Utilize

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Operators, sensors, and transfer modules coordinating execution or data movement with Apache Hive.
- Components managing Hive partition polling, HQL query dispatch, and table statistics collection.

### Rules

- **R-ABC1F447-001** MUST: Sensor operators polling Hive partitions MUST utilize either HiveMetastoreHook for Thrift client filter queries or direct metastore relational SQL queries when subpartition index optimization is required.

### Verify

- Discover and execute the project test runner targeted at the Hive provider integration test suite.
- Discover the static analysis and linting script in the repository to verify compliance with hook abstraction rules.

**Accept when:**

- All provider sensor and operator tests pass using mock or live hook connections without direct socket or driver instantiations in operator classes.
- Static verification scripts confirm that all external client communication is mediated through hook abstractions.
- Transfer operations clean up temporary staging buffers upon task completion or failure.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executing mock and integration checks against provider operators and hooks.
- Verified by: Static analysis rules verifying separation between operator logic and protocol client instantiation.
- Verified by: Peer code review across all provider module pull requests.
- Violation handling: Pull requests introducing direct connection or driver management within operators will be blocked in CI.
- Violation handling: Violations identified in existing code will be tracked as technical debt and refactored into dedicated hooks.
- Exception process: Submit an architectural deviation request outlining why existing hook abstractions or staging mechanisms cannot support the workload.
- Exception process: Obtain approval from the data platform architecture lead before introducing custom client handling.
</enforcement>
