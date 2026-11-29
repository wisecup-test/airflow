---
version: 2
name: cross-cutting-partition-sensing-implementations-provid-6cd3
description: "Apache Hive Service Protocol and Hook Abstraction Architecture: Partition Sensing Implementations Provide Direct Database"
metadata:
  actual:
    adr_id: 6cd387d8-9b1d-4bfb-9c3c-357dbd14c972
    status: accepted
    candidate_group_id: bcea2817-b577-40a0-9cba-f6115ca9e4f7
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/**
---

# Apache Hive Service Protocol and Hook Abstraction Architecture: Partition Sensing Implementations Provide Direct Database

Scope: applies to `providers/apache/hive/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All provider operators, sensors, and transfer classes interacting with external Apache Hive services.
- Integration modules managing connection lifecycles for Hive Metastore, HiveServer2, or Hive CLI endpoints.

### Rules

- **R-6CD387D8-001** SHOULD: Partition sensing implementations SHOULD provide direct database query mechanisms when remote RPC filter evaluation degrades performance on complex partition hierarchies.

### Verify

- Discover and execute the repository static analysis suite to verify that all operator and sensor classes adhere to protocol hook delegation and template field declarations.
- Discover and execute the provider test runner to validate partition sensing contracts, query template rendering, and file staging transfer routines.

**Accept when:**

- All operators and sensors instantiate external service communication exclusively through designated hook abstractions.
- Unit and integration test suites for transfer operators successfully stage and clean up local temporary files during data transfer executions.
- Partition sensors conform to the polling contract by returning boolean readiness statuses without raising unhandled protocol exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites validating operator and sensor lifecycle contracts.
- Verified by: Static analysis rule enforcement verifying hook delegation and template field declarations.
- Verified by: Peer code reviews confirming external client abstractions and cancellation propagation logic.
- Violation handling: Tasks attempting direct transport or driver instantiation without hook abstractions are blocked in review.
- Violation handling: Static analysis failures must be resolved prior to integration into mainline branches.
- Exception process: Direct database querying exceptions require documented performance justification demonstrating Thrift API index limitations.
- Exception process: Architectural exceptions must receive formal approval from the review board prior to merging.
</enforcement>
