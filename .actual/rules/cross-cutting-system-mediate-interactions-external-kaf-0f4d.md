---
version: 2
name: cross-cutting-system-mediate-interactions-external-kaf-0f4d
description: "confluent_kafka Integration Protocol via Hierarchical Hooks and Deferrable Triggers: System Mediate Interactions External Kafka Clusters"
metadata:
  actual:
    adr_id: 0f4dbe2d-65ad-4de6-9665-4aedc6c83d98
    status: accepted
    candidate_group_id: 69e5a4ed-c784-463c-9264-fa5d48b51457
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/**
---

# confluent_kafka Integration Protocol via Hierarchical Hooks and Deferrable Triggers: System Mediate Interactions External Kafka Clusters

Scope: applies to `providers/apache/kafka/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- All operators, hooks, sensors, and deferrable triggers interacting directly with Apache Kafka or managed Kafka services.
- Internal messaging queue provider integrations mapping Kafka endpoints to platform asset watchers.

### Rules

- **R-0F4DBE2D-001** MUST: The system MUST mediate all interactions with external Kafka clusters through specialized hooks inheriting from KafkaBaseHook to encapsulate confluent_kafka client instantiation, connection metadata parsing, and authentication callbacks.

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
