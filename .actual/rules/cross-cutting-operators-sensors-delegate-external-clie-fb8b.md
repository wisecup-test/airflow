---
version: 2
name: cross-cutting-operators-sensors-delegate-external-clie-fb8b
description: "Apache Hive Provider Public API Integration Contracts: Operators Sensors Delegate External Client Network"
metadata:
  actual:
    adr_id: fb8baee1-299b-49e8-88b3-723ab432b84b
    status: accepted
    candidate_group_id: 9c163d14-2a87-47a5-b633-0461648e2432
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Public API Integration Contracts: Operators Sensors Delegate External Client Network

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Public operators, sensors, and transfer classes implementing integration with external Apache Hive instances and related data stores.
- Lifecycle methods responsible for task execution, partition sensing, and bidirectional dataset transfer.

### Rules

- **R-FB8BAEE1-001** MUST: Operators and sensors MUST delegate external client network communication, connection resolution, and transport execution to dedicated hook classes rather than executing raw client calls directly within lifecycle methods.

### Verify

- Discover and execute the project test runner for provider integration test suites.
- Discover and execute the repository static analysis tools to verify public interface contract signatures.
- Discover and execute the code style and contract verification suites across all provider operator and sensor implementations.

**Accept when:**

- All unit and integration test suites for provider operators, sensors, and transfer modules pass successfully without regression.
- Static contract analysis confirms all public integration classes define required lifecycle methods and template field attributes.
- Schema conversion and type mapping functions produce valid target data structures without unhandled data type exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites validating operator and sensor lifecycle adherence during continuous integration.
- Verified by: Static type checking and interface contract validation across all exposed provider classes.
- Verified by: Peer code review ensuring hook separation and declarative template field definitions for new integrations.
- Violation handling: Rejection of pull requests containing direct client driver calls or missing template field declarations.
- Violation handling: Static analysis failure flags raised for undeclared templated properties or unhandled schema types.
- Violation handling: Blocking builds when public interface signatures violate base operator or sensor contract structures.
- Exception process: Submit an architectural change request detailing client constraints that prevent hook delegation or standard lifecycle implementation.
- Exception process: Obtain approval from the provider integration review committee before merging non-standard interface contracts.
- Exception process: Document all custom execution lifecycles and parameter handling behaviors in the public interface documentation.
</enforcement>
