---
version: 2
name: 8e37dc3e-781b-4328-949e-8a6d19c445f6-apache-livy-integration-boundary-via-dedicated-hook-and-operator-abstractions-external-interactions-apache-livy-rest-service
description: "Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: External Interactions Apache Livy Rest Service"
metadata:
  actual:
    adr_id: 8e37dc3e-781b-4328-949e-8a6d19c445f6
    status: accepted
    candidate_group_id: 3733d101-4973-4bfc-bce4-eb0c322ac0b1
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - src/airflow/providers/apache/livy/**
---

# Apache Livy Integration Boundary via Dedicated Hook and Operator Abstractions: External Interactions Apache Livy Rest Service

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/livy`

Applies to:
- `src/airflow/providers/apache/livy/**`

## Context

- Workflow orchestrators need to dispatch and monitor remote Spark jobs through external REST services such as Apache Livy.
- Direct communication with external endpoints inside task execution units entangles networking protocols with workflow lifecycle management.
- A standardized separation between connection-aware hooks and execution-aware operators ensures consistent authentication, error wrapping, and resource cleanup.
- Long-running batch jobs require flexible execution modes that accommodate both synchronous worker-slot polling and asynchronous trigger-based deferral.

## Problem Statement

Integrating external job submission and distributed execution engines directly within workflow execution tasks introduces tight coupling between HTTP transport protocols, payload serialization, state polling, and task orchestration logic. Without a disciplined client boundary abstraction, task operators risk duplicating connection handling, error translation, and cleanup mechanics, while preventing efficient operational transitions between synchronous worker polling and asynchronous deferrable execution.

## Decision

- **R-8E37DC3E-001** MUST: All external interactions with the Apache Livy REST service MUST be encapsulated within a dedicated internal client hook subclassing the base HTTP hook abstraction, isolating transport, request formation, and endpoint communication from task execution components.

## Policy Block

In scope:

- Internal API boundaries coordinating execution with external Apache Livy batch REST services.
- Workflow execution operators and hooks managing external job submission, lifecycle tracking, log aggregation, and cancellation.

Out of scope:

- In-process execution tasks that do not communicate across network boundaries.
- Integrations with native distributed compute engines that bypass REST endpoints.

## Rationale

- Encapsulating REST endpoints and HTTP communication in a dedicated hook ensures that connection management, header propagation, and authentication remain decoupled from task orchestration.
- Pre-validating batch submission arguments in the hook boundary prevents malformed requests from reaching the external service, catching configuration issues early.
- Centralizing terminal state enumeration and log parsing within the hook ensures consistent execution status reporting across both synchronous polling and asynchronous deferral triggers.
- Standardizing lifecycle cancellation via dedicated session deletion methods guarantees external compute resources are not orphaned when workflow tasks are killed.

## Consequences

Positive:

- Isolates transport mechanics, authentication, and endpoint schemas into a single reusable hook abstraction.
- Enables seamless switching between synchronous worker-slot execution and asynchronous deferral without altering underlying endpoint logic.
- Guarantees consistent cancellation handling and batch termination across diverse workflow execution contexts.
- Simplifies automated unit testing by allowing the hook interface to be cleanly mocked independently of external network infrastructure.

Negative:

- Introduces an additional layer of indirection requiring synchronization between hook methods and operator interfaces.
- Requires dual maintenance of synchronous polling and trigger-based deferral state machines.
- Demands strict mapping and translation between external service error models and internal exception hierarchies.

## Alternatives

- Direct HTTP Execution within Operator (rejected)
  Rejected because: Directly embedding HTTP requests and response parsing in operator classes tightly couples transport protocol mechanics with task execution semantics and prevents reuse across operators, sensors, and deferrable triggers.
  When valid: Only in single-use throwaway proof-of-concept scripts with no requirements for lifecycle management or deferral.
- External Third-Party SDK Adoption (rejected)
  Rejected because: Adopting an external client library introduces unmanaged transitive dependencies and circumvents the framework connection management and authentication architecture.
  When valid: When an external vendor provides an officially maintained SDK with native support for the host execution framework.

## Risks

- External service REST API schema changes may cause payload deserialization failures or unhandled status response codes.
  Mitigation: Encapsulate response parsing and HTTP error translation within hook methods backed by comprehensive interface contract test coverage.
  Owner: Integration Engineering Team
- Synchronous polling for long-running batch completion blocks worker execution slots, reducing system throughput.
  Mitigation: Implement deferrable triggers that yield execution slots during wait intervals and resume only upon state transitions.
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
- Encapsulate all external service endpoint prefixes, authentication headers, and connection parameters within the hook initialization logic, ensuring credentials and connection properties remain decoupled from task definitions.
- Expose batch state enumerations and terminal state sets on the hook to allow operators and triggers to evaluate job completion deterministically across synchronous and asynchronous execution modes.
- Implement resource cleanup routines in the operator termination handler to guarantee deletion of remote batch sessions upon cancellation or timeout.

## Continuation Context

Verify commands:

- test -d "$(git rev-parse --show-toplevel)" && echo "Repository root verified; execute discovered project test runner targeting internal hook and operator suites"
- echo "Execute project static analysis and type validation tools against provider boundary modules"

Accept when:

- All unit and integration tests for the hook and operator boundary pass successfully with zero network leaks in mock suites.
- Static type analysis and linting checks for internal API contract adherence complete with zero diagnostics.
- Batch lifecycle operations including submission, state polling, deferral resumption, and termination cleanup successfully handle external service responses.

## Enforcement

- Verified by: Automated continuous integration test suites enforcing unit and integration contracts.
- Verified by: Static analysis and architectural boundary verification checks during code review.
- Violation handling: Pull requests bypassing hook boundaries or making direct external network calls from operators are blocked from merging.
- Violation handling: Violations identified in existing modules must be refactored into compliant hook and operator separation.
- Exception process: Exceptions require documented justification detailing technical constraints and approval from the integration architecture review board.
