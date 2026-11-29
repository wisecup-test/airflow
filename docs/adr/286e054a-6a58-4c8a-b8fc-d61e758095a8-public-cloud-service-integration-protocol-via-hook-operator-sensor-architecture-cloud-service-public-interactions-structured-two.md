---
version: 2
name: 286e054a-6a58-4c8a-b8fc-d61e758095a8-public-cloud-service-integration-protocol-via-hook-operator-sensor-architecture-cloud-service-public-interactions-structured-two
description: "Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Cloud Service Public Interactions Structured Two"
metadata:
  actual:
    adr_id: 286e054a-6a58-4c8a-b8fc-d61e758095a8
    status: accepted
    candidate_group_id: 19b262ed-50d2-4ab1-ace8-e422f6c7a877
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/**
---

# Public Cloud Service Integration Protocol via Hook-Operator-Sensor Architecture: Cloud Service Public Interactions Structured Two

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/**`

## Context

- Public cloud provider integrations require communication with heterogeneous remote services spanning object storage, serverless compute, and analytical databases.
- Directly embedding authentication credentials, external SDK client instances, and remote HTTP/RPC calls within task execution logic produces tight coupling and code duplication across execution units.
- Orchestration workflows require standardized lifecycle management including task execution, status polling, cancellation handling, and external console linking.

## Problem Statement

Integrating public cloud services directly into orchestration operators and sensors leads to duplicated authentication handling, scattered SDK client lifecycles, brittle cancellation handling, and tight coupling between workflow tasks and external service network protocols.

## Decision

- **R-286E054A-001** MUST: Cloud service public API interactions MUST be structured into a two-tier protocol hierarchy where low-level client communication, authentication credential resolution, and endpoint configurations are encapsulated within dedicated Hook classes, while workflow execution, state polling, and lifecycle signaling are orchestrated by Operator and Sensor classes.

## Policy Block

In scope:

- All integration modules, operators, sensors, and log handlers interfacing with public cloud service APIs.

Out of scope:

- Internal orchestration framework utilities and core scheduling mechanisms that do not interface with external cloud APIs.

## Rationale

- Encapsulating public API clients and credential extraction within dedicated Hook abstractions ensures centralized connection management and consistent security handling.
- Exposing Hooks to Operators and Sensors via cached properties guarantees that external connections are only created when task execution occurs, preventing performance degradation during workflow parsing.
- Separating long-running job monitoring and cancellation into distinct operator lifecycle methods ensures external resources are properly released when tasks are terminated.

## Consequences

Positive:

- Decouples external client transport protocols, SDK dependencies, and authentication logic from task scheduling and execution state machines.
- Enables reuse of authenticated cloud service connections across diverse orchestration components including batch operators, polling sensors, and remote log handlers.
- Simplifies unit and integration testing by allowing test doubles to be substituted at the hook protocol boundary without mocking raw network transports.

Negative:

- Introduces multi-class delegation overhead requiring distinct Hook, Operator, and Sensor definitions for each external service capability.
- Requires consistent synchronization between Hook API updates and dependent Operator or Sensor signatures across provider releases.

## Alternatives

- Directly embed cloud SDK client initialization, authentication handling, and API calls within Operator and Sensor classes (rejected)
  Rejected because: Couples task orchestration logic with external transport protocols and credential parsing, preventing client reuse across operators, sensors, and logging handlers
  When valid: Simple single-purpose scripts with no shared connection abstraction or multi-task workflows
- Instantiate external SDK clients through a centralized static registry without object-oriented hook abstractions (rejected)
  Rejected because: Hinders dynamic connection configuration per task instance, complicates credential scoping across multiple tenant connections, and limits testability via standard dependency substitution
  When valid: Microservice environments with static single-tenant credentials configured entirely at boot time

## Risks

- Leaked remote compute jobs or hanging background processes when task instances are aborted or killed during execution.
  Mitigation: Implement explicit cancellation handlers in operators to invoke remote termination routines on the underlying hook when tasks are aborted.
  Owner: engineering team
- Excessive connection overhead or rate limiting caused by repeated client instantiations during sensor polling loops.
  Mitigation: Utilize cached property patterns and connection pooling within hook clients to ensure efficient session reuse across polling intervals.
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
- Hook instances should be instantiated lazily via cached properties within operators and sensors to prevent eager client initialization during DAG parsing.
- Remote service job states should be categorized into terminal and non-terminal groups using standardized enumerations to ensure predictable polling loops.

## Continuation Context

Verify commands:

- Discover the project verification script from the repository manifest and execute static analysis to verify that operators and sensors delegate cloud client calls to hook abstractions.
- Discover and run the project test execution command to validate that hook credential resolution and operator cancellation handlers pass integration tests.

Accept when:

- Static analysis confirms that no operator or sensor directly instantiates external cloud SDK clients or parses connection credentials outside of dedicated hook classes.
- All operator execution, cancellation, and sensor polling workflows successfully interact with external cloud service APIs exclusively through verified hook protocol interfaces.

## Enforcement

- Verified by: Automated static analysis checks enforcing architectural layer boundaries between orchestration tasks and external client SDKs.
- Verified by: Peer review verification of newly introduced operators, sensors, and hook protocols during code integration.
- Violation handling: Pull requests containing direct SDK client calls or raw connection credential parsing within operators or sensors will be blocked until refactored into appropriate hook abstractions.
- Exception process: Exceptions must be requested via architectural review with documented justification demonstrating why client encapsulation in a hook is impractical.
