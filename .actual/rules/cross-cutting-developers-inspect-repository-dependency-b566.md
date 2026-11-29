---
version: 2
name: cross-cutting-developers-inspect-repository-dependency-b566
description: "confluent_kafka Client Encapsulation in Specialized Provider Hooks: Developers Inspect Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: b5669cd7-73ca-48d1-bdae-7ac212ad55ad
    status: accepted
    candidate_group_id: 5ac6bdc4-e8ba-4023-a9e2-bef0f6729b8c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# confluent_kafka Client Encapsulation in Specialized Provider Hooks: Developers Inspect Repository Dependency Manifest Lock

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Kafka connection management and client lifecycle handling in provider hook modules
- Kafka producer, consumer, and topic administrative operations

### Rules

- **R-B5669CD7-001** MUST: Developers MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of confluent_kafka before utilizing client capabilities.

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
