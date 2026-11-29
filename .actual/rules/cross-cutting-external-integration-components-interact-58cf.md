---
version: 2
name: cross-cutting-external-integration-components-interact-58cf
description: "Apache Hive Provider Public API Integration Contracts: External Integration Components Interacting Apache Hive"
metadata:
  actual:
    adr_id: 58cf6c6f-7ae2-4ed8-923f-121d30d958f7
    status: accepted
    candidate_group_id: 9c163d14-2a87-47a5-b633-0461648e2432
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Public API Integration Contracts: External Integration Components Interacting Apache Hive

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/**`.

These rules are ALWAYS ACTIVE for:
- Public operators, sensors, and transfer classes implementing integration with external Apache Hive instances and related data stores.
- Lifecycle methods responsible for task execution, partition sensing, and bidirectional dataset transfer.

### Rules

- **R-58CF6C6F-001** MUST: All external integration components interacting with Apache Hive services MUST implement public operator or sensor contracts by subclassing BaseOperator or BaseSensorOperator and exposing standardized execution lifecycle methods.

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
