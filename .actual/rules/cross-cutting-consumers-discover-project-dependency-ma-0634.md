---
version: 2
name: cross-cutting-consumers-discover-project-dependency-ma-0634
description: "Adoption of confluent_kafka for Kafka Hook Client Management: Consumers Discover Project Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 063473a1-6ac0-4c89-b7bb-07124f3251f2
    status: accepted
    candidate_group_id: 1e655c77-bfc9-4e09-8594-f8316befe4b4
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# Adoption of confluent_kafka for Kafka Hook Client Management: Consumers Discover Project Dependency Manifest Lock

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka provider hooks and client abstraction layers interacting with Kafka clusters.

### Rules

- **R-063473A1-001** MUST: Consumers MUST discover the project dependency manifest and lock artifact to verify the exact resolved version of confluent_kafka before utilizing its client interfaces.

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
