---
version: 2
name: cross-cutting-before-implementing-modifying-kafka-inte-460c
description: "Apache Kafka Provider Hook Abstractions and Dynamic Callable Dispatch: Before Implementing Modifying Kafka Integration Components"
metadata:
  actual:
    adr_id: 460cfc0a-bab0-4fee-b363-ed95336e1564
    status: accepted
    candidate_group_id: a2b38709-a9b3-479c-8a6a-b9b248314aa3
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Apache Kafka Provider Hook Abstractions and Dynamic Callable Dispatch: Before Implementing Modifying Kafka Integration Components

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Tasks, operators, and triggers producing messages to or consuming messages from Apache Kafka clusters within the workflow orchestration framework.
- Custom callables dynamically invoked for Kafka message generation and message payload processing.

### Rules

- **R-460CFC0A-001** MUST: Before implementing or modifying Kafka integration components, developers MUST inspect the repository lock artifact to verify the exact resolved version of the client library and confirm all referenced APIs against official version documentation.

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
