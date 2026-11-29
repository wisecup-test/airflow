---
version: 2
name: cross-cutting-producer-hook-implementations-instantiat-716d
description: "confluent_kafka Client Encapsulation in Specialized Provider Hooks: Producer Hook Implementations Instantiate Confluent Kafka"
metadata:
  actual:
    adr_id: 716d1c70-f856-4bd2-821b-37053027cd1e
    status: accepted
    candidate_group_id: 5ac6bdc4-e8ba-4023-a9e2-bef0f6729b8c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# confluent_kafka Client Encapsulation in Specialized Provider Hooks: Producer Hook Implementations Instantiate Confluent Kafka

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka connection management and client lifecycle handling in provider hook modules
- Kafka producer, consumer, and topic administrative operations

### Rules

- **R-716D1C70-001** MUST: Producer hook implementations MUST instantiate confluent_kafka Producer objects via internal factory methods supplying connection configuration parameters.

### Verify

- Discover and execute the project test suites covering Kafka provider hook implementations.
- Discover and execute static type analysis across the provider codebase to verify hook method contracts.

**Accept when:**

- All unit and integration test suites covering Kafka hook implementations execute successfully.
- Static type analysis verifies the signatures and return types of Producer, Consumer, and AdminClient factory methods.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites
- Verified by: Static type checking and interface verification pipelines
- Verified by: Peer review of provider hook pull requests
- Violation handling: Continuous integration checks fail when client instances bypass hook encapsulation.
- Violation handling: Pull request reviewers reject direct client instantiation in favor of specialized hooks.
- Exception process: Submit an architectural review request documenting technical requirements that cannot be accommodated by standard hook abstractions.
- Exception process: Obtain review approval and document the architectural rationale before implementation.
</enforcement>
