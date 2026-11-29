---
version: 2
name: cross-cutting-when-adopting-versioned-streaming-depend-90a5
description: "ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: When Adopting Versioned Streaming Dependencies Consumers"
metadata:
  actual:
    adr_id: 90a5c1be-29a0-465a-a3b0-afbeba8315a8
    status: accepted
    candidate_group_id: 94976af8-dd95-4b45-89f9-916bbc314b2b
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/operators/**
---

# ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: When Adopting Versioned Streaming Dependencies Consumers

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/operators/**`.

These rules are ALWAYS ACTIVE for:
- Workflow tasks consuming message streams or micro-batches from Kafka topics.
- Data ingestion pipelines requiring coordinated offset commits and message processing callables.

### Rules

- **R-90A5C1BE-001** MUST: When adopting versioned streaming dependencies, consumers MUST inspect the project lock artifact to resolve the exact dependency version and verify API compatibility before implementation.

### Verify

- Discover the repository test runner from the project configuration and execute tests targeting Kafka operator modules.
- Discover the static analysis tool from repository manifests and run syntax and type checks on consumer operator definitions.

**Accept when:**

- Unit and integration tests for ConsumeFromTopicOperator pass without errors.
- Static analysis validates mutual exclusivity between apply_function and apply_function_batch without type violations.
- Pre-execution checks verify that enable.auto.commit is set to false when manual commit cadences are specified.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites verifying operator contract validation and offset commit logic.
- Verified by: Pull request code reviews inspecting consumer operator configurations and callable definitions.
- Verified by: Static linting and type checking verifying parameter schemas and mutual exclusivity rules.
- Violation handling: Continuous integration checks block pull requests that instantiate invalid operator argument combinations.
- Violation handling: Runtime exceptions halt task execution upon detecting simultaneous apply_function and apply_function_batch arguments or invalid commit cadences.
- Exception process: Exceptions must be submitted via architectural review request documenting external offset persistence mechanisms and approved by the Data Architecture Lead.
</enforcement>
