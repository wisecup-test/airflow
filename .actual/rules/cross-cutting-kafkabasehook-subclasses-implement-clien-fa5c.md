---
version: 2
name: cross-cutting-kafkabasehook-subclasses-implement-clien-fa5c
description: "Confluent Kafka Client Abstraction via KafkaBaseHook: Kafkabasehook Subclasses Implement Client Factory Methods"
metadata:
  actual:
    adr_id: fa5cd325-e95c-4077-93f0-a8936c0d3471
    status: accepted
    candidate_group_id: 3b79598d-d587-4e62-a70e-3ea6ce159285
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Confluent Kafka Client Abstraction via KafkaBaseHook: Kafkabasehook Subclasses Implement Client Factory Methods

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- All internal integration hooks and operators interacting with external streaming message broker clients.
- Connection management modules responsible for parsing client configuration parameters and credentials.

### Rules

- **R-FA5CD325-001** MUST: KafkaBaseHook subclasses MUST implement client factory methods to deserialize connection configuration dictionaries and validate required network coordinates before instantiating client drivers.

### Verify

- Discover and execute the repository unit and integration test runners covering provider hook and operator suites.
- Discover and execute the repository static analysis and architectural linting suites to ensure no direct client instantiations exist outside hook modules.

**Accept when:**

- All client instantiation and configuration extraction logic passes automated unit and contract test suites.
- Static analysis and lint suites confirm no direct client library instantiation bypasses the hook abstraction layer.
- Integration checks verify proper offset management and callback delegation under configured consumer operational parameters.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks enforcing hook-mediated client construction.
- Verified by: Peer review during pull request inspections to verify compliance with internal API boundaries.
- Verified by: Comprehensive test suites validating connection configuration extraction and lifecycle management.
- Violation handling: Static analysis failures and lint errors block integration pull requests automatically.
- Violation handling: Direct client instantiations outside designated hooks must be refactored to consume hook abstractions prior to merge.
- Exception process: Exception requests must be submitted through an architectural review with justification for bypassing hook-mediated client management.
- Exception process: Temporary exemptions require explicit approval and automated tracking with scheduled deprecation timelines.
</enforcement>
