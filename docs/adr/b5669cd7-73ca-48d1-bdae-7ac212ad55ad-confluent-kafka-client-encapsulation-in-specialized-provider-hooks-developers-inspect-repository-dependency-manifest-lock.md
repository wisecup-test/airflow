---
version: 2
name: b5669cd7-73ca-48d1-bdae-7ac212ad55ad-confluent-kafka-client-encapsulation-in-specialized-provider-hooks-developers-inspect-repository-dependency-manifest-lock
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/hooks/**`

## Context

- Interactions with Kafka clusters require managing distinct client lifecycles across message production, consumption, and cluster administration boundaries.
- Decoupling low-level streaming configurations from workflow orchestration requires standardized hook abstractions that mediate connection retrieval and credentials.
- The codebase establishes specialized hook interfaces inheriting from a common base class to wrap distinct client types and encapsulate callback mechanics.

## Problem Statement

Directly managing low-level streaming clients across workflow tasks causes fragmented connection handling, inconsistent error callback dispatch, and duplicated topic administration logic.

## Decision

- **R-B5669CD7-001** MUST: Developers MUST inspect the repository dependency manifest and lock artifact to resolve the exact locked version of confluent_kafka before utilizing client capabilities.

## Policy Block

In scope:

- Kafka connection management and client lifecycle handling in provider hook modules
- Kafka producer, consumer, and topic administrative operations

Out of scope:

- Generic message queue integrations outside Kafka cluster protocols
- Non-streaming external service hook implementations

## Rationale

- Encapsulating confluent_kafka clients within specialized hooks standardizes parameter mapping and error callback dispatch across producer and consumer domains.
- Subclassing KafkaBaseHook ensures consistent connection discovery, credential resolution, and configuration reuse.
- Explicitly handling topic administration exceptions preserves idempotency during automated resource provisioning.

## Consequences

Positive:

- Unifies connection resolution and credential management across all Kafka client roles.
- Standardizes error callback handling and topic subscription logic.
- Preserves idempotency during automated topic administration operations.

Negative:

- Introduces class hierarchy indirection across producer, consumer, and administrative implementations.
- Requires maintaining hook wrappers alongside underlying confluent_kafka client updates.

## Alternatives

- Direct instantiation of confluent_kafka clients within workflow execution tasks (rejected)
  Rejected because: Couples execution logic directly to client configurations and bypasses centralized connection and credential management.
  When valid: Ad-hoc scripts where centralized connection lifecycles are unnecessary.
- A monolithic Kafka hook combining producer, consumer, and administration APIs (rejected)
  Rejected because: Violates interface segregation by coupling distinct streaming roles and callback lifecycles into a single class.
  When valid: Microservices requiring tightly coupled bidirectional streaming on a single connection.

## Risks

- Misconfigured error callbacks causing silent failures or stalled consumer processing.
  Mitigation: Enforce default error callback resolution and validate dynamic callback loading via verified utility functions.
  Owner: engineering team
- Unhandled administrative futures masking topic provisioning failures.
  Mitigation: Inspect administrative future results synchronously and catch domain-specific KafkaException instances.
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
- Ensure client configuration mappings are shallow-copied before injecting runtime callbacks to avoid mutating base connection dictionaries.
- Subscribe consumers to designated topics immediately upon connection retrieval to preserve predictable consumer states.

## Continuation Context

Verify commands:

- Discover and execute the project test suites covering Kafka provider hook implementations.
- Discover and execute static type analysis across the provider codebase to verify hook method contracts.

Accept when:

- All unit and integration test suites covering Kafka hook implementations execute successfully.
- Static type analysis verifies the signatures and return types of Producer, Consumer, and AdminClient factory methods.

## Enforcement

- Verified by: Automated continuous integration test suites
- Verified by: Static type checking and interface verification pipelines
- Verified by: Peer review of provider hook pull requests
- Violation handling: Continuous integration checks fail when client instances bypass hook encapsulation.
- Violation handling: Pull request reviewers reject direct client instantiation in favor of specialized hooks.
- Exception process: Submit an architectural review request documenting technical requirements that cannot be accommodated by standard hook abstractions.
- Exception process: Obtain review approval and document the architectural rationale before implementation.
