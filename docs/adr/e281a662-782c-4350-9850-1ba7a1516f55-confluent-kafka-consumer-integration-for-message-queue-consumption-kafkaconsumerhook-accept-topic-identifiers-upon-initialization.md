---
version: 2
name: e281a662-782c-4350-9850-1ba7a1516f55-confluent-kafka-consumer-integration-for-message-queue-consumption-kafkaconsumerhook-accept-topic-identifiers-upon-initialization
description: "confluent_kafka Consumer Integration for Message Queue Consumption: Kafkaconsumerhook Accept Topic Identifiers Upon Initialization"
metadata:
  actual:
    adr_id: e281a662-782c-4350-9850-1ba7a1516f55
    status: accepted
    candidate_group_id: 8ae9437b-a36b-4a39-8262-f0930a4506e7
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# confluent_kafka Consumer Integration for Message Queue Consumption: Kafkaconsumerhook Accept Topic Identifiers Upon Initialization

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/hooks/**`

## Context

- Message ingestion workloads require interaction with Apache Kafka brokers to subscribe to topics and stream message records.
- Direct instantiation of external client instances without standardized configuration defaults leads to inconsistent error handling and unmanaged connection parameters across integration boundaries.
- Integration components encapsulate message queue client lifecycle management by subclassing base connection hooks and providing defensive configuration copying.

## Problem Statement

Consuming messages from Kafka brokers across integration boundaries requires consistent error handling, topic subscription, and connection configuration. Uncoordinated client instantiation risks leaking unhandled authentication errors, omitting critical error callbacks, and duplicating topic subscription logic across calling components.

## Decision

- **R-E281A662-001** MUST: KafkaConsumerHook MUST accept topic identifiers upon initialization and invoke subscribe on the underlying Consumer client prior to returning the client instance from get_consumer.

## Policy Block

In scope:

- Components establishing connections and consuming records from Apache Kafka message queue brokers.
- Hook classes extending base messaging connections to subscribe to message topics.

Out of scope:

- Publishing workflows that exclusively produce messages to Kafka brokers without consumer group coordination.
- Integration hooks communicating with non-Kafka message queues or storage backends.

## Rationale

- Centralizing confluent_kafka Consumer construction in KafkaConsumerHook ensures uniform client initialization and topic subscription across all consumer pipelines.
- Defensive copying of connection configuration dictionaries prevents unexpected mutations across concurrent or sequential client initializations.
- Dynamic resolution and fallback assignment for error_cb ensures that critical transport and cluster errors are routed through verified handler routines.
- Mapping broker authentication issues to KafkaAuthenticationError establishes a predictable error contract for upstream workflow error management.

## Consequences

Positive:

- Provides a unified boundary for Kafka consumer creation, reducing code duplication in topic subscription workflows.
- Enforces consistent error callback routing and typed exception handling for broker authentication errors.
- Prevents unintended configuration mutation through shallow copying prior to client instantiation.

Negative:

- Couples message consumption components to the specific hook abstraction and confluent_kafka client interface.
- Dynamic callback string loading introduces runtime failure risks if configured import paths are invalid.

## Alternatives

- Direct unencapsulated instantiation of confluent_kafka Consumer in pipeline tasks (rejected)
  Rejected because: Bypasses centralized connection management, duplicates topic subscription calls, and leads to inconsistent error callback handling.
  When valid: Lightweight standalone scripts that execute outside the workflow orchestration framework.
- Generic message queue abstraction layer decoupling broker implementations (rejected)
  Rejected because: Adds unnecessary indirection when Apache Kafka is the designated message broker, obscuring driver-specific configuration options.
  When valid: Systems required to support hot-swapping between Kafka and incompatible queue backends without configuration changes.

## Risks

- Invalid dynamic import string in the error_cb configuration causes client instantiation failure.
  Mitigation: Validate import paths during configuration ingestion and fall back to the default error_callback.
  Owner: Integration Engineering Team
- Topic subscription failure during client retrieval leaves consumer in an unassigned state.
  Mitigation: Ensure get_consumer verifies topic presence and validates consumer subscription status prior to client return.
  Owner: Integration Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Subclass KafkaBaseHook to inherit default connection identifier resolution and connection credential extraction.
- Ensure that custom error callbacks passed through configuration adhere to the callback signature expected by the underlying message queue client.

## Continuation Context

Verify commands:

- Discover the project test runner from repository configuration and execute the integration test suite covering messaging hooks.
- Discover the project static analysis and linting tools from repository configuration and run verification on the integration boundary modules.

Accept when:

- All unit and integration tests covering Kafka consumer hook initialization, error callback configuration, and topic subscription pass without error.
- Static type checks and linter suites report zero violations across the message queue boundary components.

## Enforcement

- Verified by: Continuous integration test suites validating hook instantiation and topic subscription behavior.
- Verified by: Architectural and peer code reviews verifying that direct message consumer instantiation is restricted to hook modules.
- Violation handling: Pull requests containing direct external client instantiation outside hook classes are rejected during code review.
- Violation handling: Continuous integration test failures caused by unhandled configuration or callback resolution errors block merges.
- Exception process: Submit an architectural review request to the integration engineering team detailing the operational constraints requiring custom consumer instantiation.
- Exception process: Document approved exceptions with expiration milestones in the repository integration exception tracker.
