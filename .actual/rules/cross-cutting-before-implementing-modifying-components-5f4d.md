---
version: 2
name: cross-cutting-before-implementing-modifying-components-5f4d
description: "confluent_kafka Integration Protocol via Hierarchical Hooks and Deferrable Triggers: Before Implementing Modifying Components That Depend"
metadata:
  actual:
    adr_id: 5f4d1d01-47aa-4f3a-b9f6-df7f4d042317
    status: accepted
    candidate_group_id: 69e5a4ed-c784-463c-9264-fa5d48b51457
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/**
---

# confluent_kafka Integration Protocol via Hierarchical Hooks and Deferrable Triggers: Before Implementing Modifying Components That Depend

Scope: applies to `providers/apache/kafka/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All operators, hooks, sensors, and deferrable triggers interacting directly with Apache Kafka or managed Kafka services.
- Internal messaging queue provider integrations mapping Kafka endpoints to platform asset watchers.

### Rules

- **R-5F4D1D01-001** MUST: Before implementing or modifying components that depend on confluent_kafka or related provider integration modules, the consumer MUST discover the project dependency manifest and resolve the exact locked version from the lock artifact in accordance with the lock-version grounding procedure.

### Verify

- Find the project test runner script in the repository configuration and run the unit test suite targeting Kafka provider hooks and triggers.
- Discover the static analysis and linting command from the repository workspace configuration and execute it across all provider integration modules.
- Discover the integration test execution workflow in the repository documentation and run tests validating Kafka connection and deferral mechanisms.

**Accept when:**

- All unit tests covering KafkaBaseHook, KafkaConsumerHook, KafkaProducerHook, and AwaitMessageTrigger pass with zero failures.
- Static analysis and linting suites report zero errors across all Kafka provider hooks, operators, and trigger modules.
- Asynchronous trigger execution and deferral workflows complete without blocking the event loop or leaking consumer connections.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites executing unit and integration verification against simulated and live Kafka cluster endpoints.
- Verified by: Automated code analysis verifying inheritance from base hook classes and proper usage of asynchronous adapters in triggers.
- Verified by: Peer code review mandatory for all provider modifications and pull requests.
- Violation handling: Pull requests bypassing KafkaBaseHook or using raw client instantiations directly in operators will be rejected by CI checks and code reviewers.
- Violation handling: Tasks that execute blocking client calls directly on asynchronous event loops without adapter wrapping will fail automated validation.
- Exception process: Submit an architectural review request outlining technical constraints that prevent utilizing the standard hook or trigger adapters, subject to approval by integration maintainers.
</enforcement>
