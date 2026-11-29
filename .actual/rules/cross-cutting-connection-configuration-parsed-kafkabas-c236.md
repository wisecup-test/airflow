---
version: 2
name: cross-cutting-connection-configuration-parsed-kafkabas-c236
description: "Adoption of confluent_kafka for Kafka Hook Client Management: Connection Configuration Parsed Kafkabasehook Validate Presence"
metadata:
  actual:
    adr_id: c236324a-f032-4cb9-9317-ca0a7cf618d3
    status: accepted
    candidate_group_id: 1e655c77-bfc9-4e09-8594-f8316befe4b4
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Kafka Hook Client Management: Connection Configuration Parsed Kafkabasehook Validate Presence

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka provider hooks and client abstraction layers interacting with Kafka clusters.

### Rules

- **R-C236324A-001** MUST: The connection configuration parsed by KafkaBaseHook MUST validate the presence of the bootstrap.servers key before passing configuration dictionaries to confluent_kafka clients.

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
