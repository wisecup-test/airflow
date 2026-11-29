---
version: 2
name: 3c05f7f1-c058-44c4-87de-95af99eefc9e-consumefromtopicoperator-controlled-message-consumption-and-commit-cadence-batch-processing-workflows-requiring-transactional-atomicity
description: "ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: Batch Processing Workflows Requiring Transactional Atomicity"
metadata:
  actual:
    adr_id: 3c05f7f1-c058-44c4-87de-95af99eefc9e
    status: accepted
    candidate_group_id: 94976af8-dd95-4b45-89f9-916bbc314b2b
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/operators/**
---

# ConsumeFromTopicOperator Controlled Message Consumption and Commit Cadence: Batch Processing Workflows Requiring Transactional Atomicity

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/operators/**`

## Context

- Ingestion of streaming events from Kafka into orchestrated batch workflows requires controlled polling intervals, finite termination conditions, and deterministic offset advancement.
- Uncoordinated message consumption risks data duplication or data loss if consumer offsets advance before downstream callables successfully process records.
- Workflows exhibit differing processing paradigms, requiring either per-message record transformations or transactional batch operations where expensive setup or multi-record processing is performed.
- Kafka connection settings default to asynchronous automatic commits, which conflicts with user-directed manual commit cadences unless explicitly inspected and governed prior to execution.

## Problem Statement

Streaming event ingestion within discrete workflow tasks risks inconsistent state and unacknowledged message loss when offset commits are disconnected from message processing success. Without a structured operator pattern, task authors must manually manage consumer polling loops, batch boundaries, callable invocation semantics, and Kafka consumer lifecycle closing, frequently causing connection leakage and duplicate or missed records.

## Decision

- **R-3C05F7F1-001** SHOULD: Batch processing workflows requiring transactional atomicity SHOULD configure commit_cadence to end_of_batch and implement apply_function_batch to process entire polled message batches.

## Policy Block

In scope:

- Workflow tasks consuming message streams or micro-batches from Kafka topics.
- Data ingestion pipelines requiring coordinated offset commits and message processing callables.

Out of scope:

- Continuous streaming topologies executed on distributed stream processing engines.
- Egress operators publishing messages to Kafka topics.

Exceptions:

- **EXC-30-001** High-throughput ingestion pipelines delegate offset management entirely to external state stores and set commit_cadence to never.
  Approval: Data Architecture Lead
  Documentation: Task definition documentation must state the external offset management mechanism.

## Rationale

- Encapsulating Kafka consumer polling inside ConsumeFromTopicOperator ensures consistent resource cleanup via consumer.close() and standardizes message processing interfaces.
- Enforcing mutual exclusivity between apply_function and apply_function_batch prevents conflicting processing models within a single execution cycle.
- Inspecting connection configuration for enable.auto.commit prevents silent offset auto-commit behavior that would bypass explicit task commit cadences.
- Providing end_of_batch and end_of_operator commit cadences allows pipelines to trade off commit latency against replay overhead during recovery.

## Consequences

Positive:

- Eliminates duplicate boilerplate consumer polling and resource cleanup logic across workflow definitions.
- Guarantees deterministic offset commit timing aligned with message callable execution.
- Validates consumer connection settings prior to execution, preventing unintended offset auto-commit divergence.
- Supports both per-record transformations and transactional batch operations through dedicated callback interfaces.

Negative:

- Synchronous polling loops block operator execution until messages arrive or the poll timeout elapses.
- Restricting execution to single-process operators limits horizontal throughput compared to distributed stream worker groups.
- Misconfigured commit cadences combined with large max_messages limits increase the volume of reprocessed messages on failure.

## Alternatives

- Ad-hoc Kafka consumer scripts executed inside generic workflow operators (rejected)
  Rejected because: Ad-hoc consumer implementations duplicate boilerplate polling logic, frequently omit robust resource cleanup on failure, and lack standardized commit cadence validation.
  When valid: Prototyping in isolated local development environments without shared workflow connection hooks.
- Default Kafka background auto-commit with unmanaged poll intervals (rejected)
  Rejected because: Asynchronous auto-commit advances offsets independently of message processing success, leading to silent data loss when downstream callable execution fails.
  When valid: Loss-tolerant telemetry streams where at-most-once delivery is acceptable and offset precision is unnecessary.

## Risks

- Long poll timeouts causing operator task blockage when subscribed topics experience low traffic or idle periods.
  Mitigation: Configure finite poll_timeout durations and tune max_messages boundaries to prevent task timeouts.
  Owner: Data Engineering Team
- Failure to disable enable.auto.commit in connection extra configuration causing offsets to advance ahead of batch processing.
  Mitigation: Pre-execution validation emits prominent warnings and configuration audits detect invalid connection parameters.
  Owner: Platform Operations Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define Kafka connections with enable.auto.commit set to false whenever configuring commit_cadence to end_of_batch or end_of_operator.
- Select apply_function for simple transformations and apply_function_batch when database connections or remote service clients should be initialized once per batch.
- Ensure max_batch_size does not exceed max_messages to avoid unexpected batch size overrides during operator execution.

## Continuation Context

Verify commands:

- Discover the repository test runner from the project configuration and execute tests targeting Kafka operator modules.
- Discover the static analysis tool from repository manifests and run syntax and type checks on consumer operator definitions.

Accept when:

- Unit and integration tests for ConsumeFromTopicOperator pass without errors.
- Static analysis validates mutual exclusivity between apply_function and apply_function_batch without type violations.
- Pre-execution checks verify that enable.auto.commit is set to false when manual commit cadences are specified.

## Enforcement

- Verified by: Automated continuous integration test suites verifying operator contract validation and offset commit logic.
- Verified by: Pull request code reviews inspecting consumer operator configurations and callable definitions.
- Verified by: Static linting and type checking verifying parameter schemas and mutual exclusivity rules.
- Violation handling: Continuous integration checks block pull requests that instantiate invalid operator argument combinations.
- Violation handling: Runtime exceptions halt task execution upon detecting simultaneous apply_function and apply_function_batch arguments or invalid commit cadences.
- Exception process: Exceptions must be submitted via architectural review request documenting external offset persistence mechanisms and approved by the Data Architecture Lead.
