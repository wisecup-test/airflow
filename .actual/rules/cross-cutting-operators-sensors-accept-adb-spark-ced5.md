---
version: 2
name: cross-cutting-operators-sensors-accept-adb-spark-ced5
description: "AnalyticDBSparkHook Client Delegation and Cached Property Lifecycle Pattern: Operators Sensors Accept Adb Spark Conn"
metadata:
  actual:
    adr_id: ced59bed-2114-4320-9650-f086883afa72
    status: accepted
    candidate_group_id: 3b44a5da-73b1-47de-af45-7bbaf86a5418
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# AnalyticDBSparkHook Client Delegation and Cached Property Lifecycle Pattern: Operators Sensors Accept Adb Spark Conn

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Task operators and sensor classes within the provider package interacting with AnalyticDB Spark services.
- Lifecycle management, execution monitoring, and termination handling of AnalyticDB Spark workloads.

### Rules

- **R-CED59BED-001** MUST: Operators and sensors MUST accept adb_spark_conn_id and region constructor parameters and pass them directly to the underlying AnalyticDBSparkHook initialization.

### Verify

- # Discover project test runner configuration and execute provider operator and sensor unit tests
- # Discover project linter configuration and verify absence of direct client instantiation outside hook classes

**Accept when:**

- Task execution and sensor polling pass all automated integration checks without direct client initialization outside AnalyticDBSparkHook.
- All operators and sensors instantiate AnalyticDBSparkHook through cached property accessors passing standard connection and region arguments.
- Application state evaluation and termination delegation strictly utilize hook state queries and terminal state definitions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static code analysis checking that operator and sensor classes delegate cloud calls to hook properties.
- Verified by: Peer code review for all new and modified provider operators and sensors.
- Verified by: Automated continuous integration test suites validating execution and sensor poke contracts.
- Violation handling: Pull requests failing to route service interaction through the hook abstraction are blocked from merging.
- Violation handling: Direct client imports or inline API transport calls in operator or sensor modules trigger automated linter failures.
- Violation handling: Non-compliant classes must be refactored to consume AnalyticDBSparkHook before acceptance.
- Exception process: Submit an architectural variance request documenting technical constraints preventing hook delegation.
- Exception process: Obtain approval from provider module maintainers and security architecture review.
- Exception process: Document the temporary deviation and register tracking issues for upstream hook feature parity.
</enforcement>
