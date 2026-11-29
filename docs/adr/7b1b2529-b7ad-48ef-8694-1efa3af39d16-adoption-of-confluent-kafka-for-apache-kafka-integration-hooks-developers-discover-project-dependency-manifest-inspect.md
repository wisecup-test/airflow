---
version: 2
name: 7b1b2529-b7ad-48ef-8694-1efa3af39d16-adoption-of-confluent-kafka-for-apache-kafka-integration-hooks-developers-discover-project-dependency-manifest-inspect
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/hooks/**`

## Context

- Integration with Apache Kafka requires reliable producer, consumer, and administrative operations across orchestrated data pipelines.
- Interfacing with Kafka clusters involves credential handling, connection configuration, and lifecycle management that benefit from shared hook abstractions.
- A standardized client library is required to ensure consistent behavior across message production, stream consumption, and topic management.

## Problem Statement

Disparate implementations of Kafka client interactions across workflows cause fragmented configuration management, inconsistent error handling, and uncoordinated client lifecycles. A unified client library and structured hook architecture are required to standardize message publishing, topic consumption, and cluster administration.

## Decision

- **R-7B1B2529-001** MUST: Developers MUST discover the project dependency manifest and inspect the repository lock or resolution artifact to determine and verify the exact resolved version of the client library before implementing or updating hook code.

## Policy Block

In scope:

- All modules implementing Apache Kafka producer, consumer, or administrative capabilities within the orchestration provider ecosystem.

Out of scope:

- Integrations interfacing with non-Kafka message brokers or external queues.
- Third-party external services communicating via HTTP or REST gateway proxies rather than direct Kafka protocol connections.

## Rationale

- Standardizing on confluent_kafka across KafkaProducerHook, KafkaConsumerHook, and KafkaAdminClientHook guarantees consistent client configuration semantics and underlying network protocol behavior.
- Subclassing KafkaBaseHook centralizes connection identifier resolution and enables shared credential retrieval across all Kafka operations.
- Providing dedicated methods for producer retrieval, topic subscription, and administrative topic creation encapsulates low-level future handling and callback management within the integration boundary.

## Consequences

Positive:

- Consolidates Kafka producer, consumer, and admin operations behind consistent hook interfaces extending a shared base hook.
- Provides high-throughput event streaming and robust topic administration through the underlying native client implementation.
- Standardizes configuration shallow copying and error callback dispatching across consumer and producer lifecycles.

Negative:

- Introduces an underlying runtime dependency on native C-bindings that must be supported across deployment environments.
- Requires explicit configuration translation to adhere to client-specific key structures and custom error handling callback signatures.

## Alternatives

- Adopting pure-Python Kafka client libraries without native extensions (rejected)
  Rejected because: Pure-Python implementations lack feature parity with the high-throughput native C-client bindings and require distinct configuration abstractions across administrative and client APIs.
  When valid: When deployment environments strictly forbid compiling or linking against native binary runtime dependencies.
- Direct ad-hoc instantiation of confluent_kafka clients in individual operator tasks without hook abstraction (rejected)
  Rejected because: Bypassing base hook patterns duplicates connection credential resolution, configuration shallow-copying, and error callback normalization across tasks.
  When valid: When developing standalone single-purpose external scripts operating entirely outside the workflow orchestration framework.

## Risks

- Native binary dependency compilation or compatibility failures across differing deployment runtime environments.
  Mitigation: Ensure deployment target container images and execution environments supply necessary precompiled wheels or shared native C runtime components.
  Owner: engineering team
- Unhandled cluster errors or unexpected broker disconnections leading to silent failure or hung tasks.
  Mitigation: Enforce standard exception handling routines that inspect KafkaException error codes to distinguish operational warnings from fatal infrastructure failures.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Extend KafkaBaseHook when implementing new Kafka integration capabilities to inherit connection credential retrieval and base logging behaviors.
- Ensure that consumer configurations isolate mutable dictionaries through shallow copies before injecting default or dynamically resolved error callbacks.
- Handle KafkaException during administrative operations to distinguish existing topics from unrecoverable cluster errors.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting checks against the Kafka provider hook modules.
- Discover and execute the repository unit test suite targeting Kafka producer, consumer, and admin client hook implementations.

Accept when:

- All Kafka hook implementations derive from the base hook and delegate connection instantiation to confluent_kafka client classes.
- Automated test suites covering Kafka producer, consumer, and admin hook interactions pass without regression.
- Lock-version grounding is validated against the repository dependency resolution artifact.

## Enforcement

- Verified by: Automated continuous integration test suites executing static analysis and unit verification on hook modules.
- Verified by: Peer code reviews on all modifications affecting Kafka provider hook classes and external client interactions.
- Violation handling: Pull requests introducing direct external Kafka client instantiations outside the approved hook classes must be rejected.
- Violation handling: Code violating configuration validation, error callback delegation, or lock-version grounding must be blocked until remediated.
- Exception process: Submit an architecture review request detailing the functional or environmental limitation preventing the use of the standardized hook abstraction.
- Exception process: Obtain sign-off from the integration architecture team and document the temporary divergence in the project tracking system.
