---
version: 2
name: cross-cutting-kafka-administrative-client-operations-m-c473
description: "Adoption of confluent_kafka for Kafka Hook Client Management: Kafka Administrative Client Operations Mediated Through"
metadata:
  actual:
    adr_id: c47396f1-8471-4706-9f52-f794ac044bbc
    status: accepted
    candidate_group_id: 1e655c77-bfc9-4e09-8594-f8316befe4b4
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Kafka Hook Client Management: Kafka Administrative Client Operations Mediated Through

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka provider hooks and client abstraction layers interacting with Kafka clusters.

### Rules

- **R-C47396F1-001** MUST: Kafka administrative and client operations MUST be mediated through the confluent_kafka library by encapsulating AdminClient instantiation within the KafkaBaseHook hierarchy.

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
