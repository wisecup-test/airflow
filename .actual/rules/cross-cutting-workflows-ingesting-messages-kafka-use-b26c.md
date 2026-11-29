---
version: 2
name: cross-cutting-workflows-ingesting-messages-kafka-use-b26c
description: "ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: Workflows Ingesting Messages Kafka Use Consumefromtopicoperator"
metadata:
  actual:
    adr_id: b26c029b-af51-4fe7-a1c8-cf25a343cefd
    status: accepted
    candidate_group_id: 94976af8-dd95-4b45-89f9-916bbc314b2b
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/operators/**
---

# ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: Workflows Ingesting Messages Kafka Use Consumefromtopicoperator

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/operators/**`.

These rules are ALWAYS ACTIVE for:
- Workflow tasks consuming message streams or micro-batches from Kafka topics.
- Data ingestion pipelines requiring coordinated offset commits and message processing callables.

### Rules

- **R-B26C029B-001** MUST: Workflows ingesting messages from Kafka MUST use ConsumeFromTopicOperator to encapsulate consumer initialization, batch polling, and offset management through KafkaConsumerHook.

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
