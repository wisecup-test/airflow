---
version: 2
name: cross-cutting-trigger-implementations-release-active-c-1e88
description: "Apache Kafka Provider Hook Abstractions and Dynamic Callable Dispatch: Trigger Implementations Release Active Consumer Connections"
metadata:
  actual:
    adr_id: 1e88ba79-958c-4bd0-8ce6-3ddcdc3d858d
    status: accepted
    candidate_group_id: a2b38709-a9b3-479c-8a6a-b9b248314aa3
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Apache Kafka Provider Hook Abstractions and Dynamic Callable Dispatch: Trigger Implementations Release Active Consumer Connections

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Tasks, operators, and triggers producing messages to or consuming messages from Apache Kafka clusters within the workflow orchestration framework.
- Custom callables dynamically invoked for Kafka message generation and message payload processing.

### Rules

- **R-1E88BA79-001** MUST: Trigger implementations MUST release active consumer connections in an asynchronous cleanup routine upon termination or event emission.

### Verify

- Discover the project test runner configuration and execute test suites targeting Kafka provider triggers and operators.
- Discover the static analysis configuration and run linters to verify adherence to hook encapsulation and callable import conventions.

**Accept when:**

- All Kafka message production and consumption components instantiate client connections through designated provider hook classes.
- Asynchronous triggers wrap blocking client calls in thread adaptation routines and execute consumer closure in cleanup hooks.
- Dynamic callable references resolve successfully and conform to signature requirements during test suite execution.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks validating that raw Kafka clients are not instantiated outside designated hook classes.
- Verified by: Peer code review verifying string import safety and asynchronous adapter usage in triggers.
- Violation handling: Pull requests containing direct client instantiation or unadapted synchronous blocking calls in triggers are blocked from merging.
- Exception process: Architectural review submission justifying why specialized low-level client features cannot be supported via existing hook abstractions.
</enforcement>
