---
version: 2
name: cross-cutting-administrative-cluster-operations-mediat-bd3b
description: "Adoption of confluent_kafka for Apache Kafka Integration Hooks: Administrative Cluster Operations Mediated Through Kafkaadminclienthook"
metadata:
  actual:
    adr_id: bd3b6bd0-45c8-47b6-b886-b68c670f3b33
    status: accepted
    candidate_group_id: a65f5b45-7d20-460e-8f96-0b194355e56c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Apache Kafka Integration Hooks: Administrative Cluster Operations Mediated Through Kafkaadminclienthook

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- All modules implementing Apache Kafka producer, consumer, or administrative capabilities within the orchestration provider ecosystem.

### Rules

- **R-BD3B6BD0-001** MUST: Administrative cluster operations MUST be mediated through KafkaAdminClientHook utilizing NewTopic definitions and inspecting completion futures for KafkaException instances.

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
