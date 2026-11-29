---
version: 2
name: cross-cutting-hook-classes-extending-kafkabasehook-acc-705a
description: "Adoption of confluent_kafka for Kafka Hook Client Management: Hook Classes Extending Kafkabasehook Access Underlying"
metadata:
  actual:
    adr_id: 705a2b83-075f-499d-bfd4-14e7ade20936
    status: accepted
    candidate_group_id: 1e655c77-bfc9-4e09-8594-f8316befe4b4
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Kafka Hook Client Management: Hook Classes Extending Kafkabasehook Access Underlying

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka provider hooks and client abstraction layers interacting with Kafka clusters.

### Rules

- **R-705A2B83-001** MUST: Hook classes extending KafkaBaseHook MUST access the underlying AdminClient instance through the cached get_conn property rather than directly instantiating client connections.

### Verify

- Discover the test runner from the repository manifest and execute the test suite covering Kafka hook implementations.
- Discover the static analysis tool from project configuration and verify compliance across provider hook modules.

**Accept when:**

- All unit and integration tests for Kafka hook classes execute successfully without connection management errors.
- Static analysis validates that Kafka client instantiation is restricted to the designated hook hierarchy.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed during continuous integration.
- Verified by: Peer code review for pull requests modifying provider hooks.
- Violation handling: Pull requests introducing direct client instantiations outside the base hook hierarchy will be rejected in review.
- Exception process: Architectural exceptions must be formally reviewed and approved by the core engineering maintainers.
</enforcement>
