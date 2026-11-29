---
version: 2
name: cross-cutting-consumer-integrations-instantiate-client-435b
description: "Adoption of confluent_kafka for Apache Kafka Integration Hooks: Consumer Integrations Instantiate Clients Through Kafkaconsumerhook"
metadata:
  actual:
    adr_id: 435ba897-4430-45e7-9e82-00665a9b895a
    status: accepted
    candidate_group_id: a65f5b45-7d20-460e-8f96-0b194355e56c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Apache Kafka Integration Hooks: Consumer Integrations Instantiate Clients Through Kafkaconsumerhook

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- All modules implementing Apache Kafka producer, consumer, or administrative capabilities within the orchestration provider ecosystem.

### Rules

- **R-435BA897-001** MUST: Consumer integrations MUST instantiate Consumer clients through KafkaConsumerHook, subscribing to configured topics and managing error callbacks via explicit configuration copying.

### Verify

- Discover and run the project static analysis and linting checks against the Kafka provider hook modules.
- Discover and execute the repository unit test suite targeting Kafka producer, consumer, and admin client hook implementations.

**Accept when:**

- All Kafka hook implementations derive from the base hook and delegate connection instantiation to confluent_kafka client classes.
- Automated test suites covering Kafka producer, consumer, and admin hook interactions pass without regression.
- Lock-version grounding is validated against the repository dependency resolution artifact.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing static analysis and unit verification on hook modules.
- Verified by: Peer code reviews on all modifications affecting Kafka provider hook classes and external client interactions.
- Violation handling: Pull requests introducing direct external Kafka client instantiations outside the approved hook classes must be rejected.
- Violation handling: Code violating configuration validation, error callback delegation, or lock-version grounding must be blocked until remediated.
- Exception process: Submit an architecture review request detailing the functional or environmental limitation preventing the use of the standardized hook abstraction.
- Exception process: Obtain sign-off from the integration architecture team and document the temporary divergence in the project tracking system.
</enforcement>
