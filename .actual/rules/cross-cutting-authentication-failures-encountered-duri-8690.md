---
version: 2
name: cross-cutting-authentication-failures-encountered-duri-8690
description: "confluent_kafka Consumer Integration for Message Queue Consumption: Authentication Failures Encountered During Kafka Broker"
metadata:
  actual:
    adr_id: 869034c5-8d4f-4fe7-be5f-2746025d4235
    status: accepted
    candidate_group_id: 8ae9437b-a36b-4a39-8262-f0930a4506e7
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# confluent_kafka Consumer Integration for Message Queue Consumption: Authentication Failures Encountered During Kafka Broker

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Components establishing connections and consuming records from Apache Kafka message queue brokers.
- Hook classes extending base messaging connections to subscribe to message topics.

### Rules

- **R-869034C5-001** MUST: Authentication failures encountered during Kafka broker interactions MUST raise KafkaAuthenticationError.

### Verify

- Discover the project test runner from repository configuration and execute the integration test suite covering messaging hooks.
- Discover the project static analysis and linting tools from repository configuration and run verification on the integration boundary modules.

**Accept when:**

- All unit and integration tests covering Kafka consumer hook initialization, error callback configuration, and topic subscription pass without error.
- Static type checks and linter suites report zero violations across the message queue boundary components.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites validating hook instantiation and topic subscription behavior.
- Verified by: Architectural and peer code reviews verifying that direct message consumer instantiation is restricted to hook modules.
- Violation handling: Pull requests containing direct external client instantiation outside hook classes are rejected during code review.
- Violation handling: Continuous integration test failures caused by unhandled configuration or callback resolution errors block merges.
- Exception process: Submit an architectural review request to the integration engineering team detailing the operational constraints requiring custom consumer instantiation.
- Exception process: Document approved exceptions with expiration milestones in the repository integration exception tracker.
</enforcement>
