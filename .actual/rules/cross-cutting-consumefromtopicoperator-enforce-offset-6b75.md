---
version: 2
name: cross-cutting-consumefromtopicoperator-enforce-offset-6b75
description: "Apache Kafka Integration via Standardized Provider Public Contracts: Consumefromtopicoperator Enforce Offset Commit Cadence Validation"
metadata:
  actual:
    adr_id: 6b7506b7-6091-4edc-b823-09239914e71c
    status: accepted
    candidate_group_id: 40131abe-3129-446d-8f5f-d8e7d622165c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Apache Kafka Integration via Standardized Provider Public Contracts: Consumefromtopicoperator Enforce Offset Commit Cadence Validation

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- All workflow tasks, sensors, triggers, and hooks that produce to, consume from, or administer Apache Kafka clusters and topics.
- Event-driven queue watchers and asset triggers integrating Apache Kafka streams into workflow scheduling.

### Rules

- **R-6B7506B7-001** MUST: ConsumeFromTopicOperator MUST enforce offset commit cadence validation and require explicit mutual exclusion between single-message and batch-processing callback functions.

### Verify

- Discover the project verification script from the repository manifest and execute the test suite targeting the Kafka provider contracts.
- Execute the repository linting and static analysis tool discovered from the project configuration to validate type contracts and interface adherence.
- Execute the integration test runner discovered from the repository automation scripts to confirm connection validation and trigger deferral flows.

**Accept when:**

- All unit and integration tests covering Kafka hooks, operators, sensors, and triggers pass without errors.
- Type checking confirms all public provider classes conform to their base class interface contracts.
- Trigger deferral, message consumption, and offset commitment workflows execute according to configured cadences without unhandled consumer exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated integration and unit test suites verifying interface compliance across provider hooks, operators, and triggers.
- Verified by: Static analysis and type checking ensuring adherence to base hook and operator contracts.
- Verified by: Mandatory peer code review for any new or modified streaming integration components.
- Violation handling: Pull requests introducing direct client usage without provider hooks are blocked by automated review gates.
- Violation handling: Static analysis warnings for unvalidated offset commit configurations fail pre-merge validation builds.
- Violation handling: Components failing trigger serialization or cleanup contracts are rejected during integration testing.
- Exception process: Submit an architecture RFC describing technical limitations that prevent using standard provider hooks or operators.
- Exception process: Obtain approval from the integration architecture team and maintainers of the event streaming provider package.
- Exception process: Document approved exceptions and migration plans in the task repository metadata.
</enforcement>
