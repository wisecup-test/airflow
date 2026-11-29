---
version: 2
name: cross-cutting-developers-discover-project-dependency-m-7b1b
description: "Adoption of confluent_kafka for Apache Kafka Integration Hooks: Developers Discover Project Dependency Manifest Inspect"
metadata:
  actual:
    adr_id: 7b1b2529-b7ad-48ef-8694-1efa3af39d16
    status: accepted
    candidate_group_id: a65f5b45-7d20-460e-8f96-0b194355e56c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Apache Kafka Integration Hooks: Developers Discover Project Dependency Manifest Inspect

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- All modules implementing Apache Kafka producer, consumer, or administrative capabilities within the orchestration provider ecosystem.

### Rules

- **R-7B1B2529-001** MUST: Developers MUST discover the project dependency manifest and inspect the repository lock or resolution artifact to determine and verify the exact resolved version of the client library before implementing or updating hook code.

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
