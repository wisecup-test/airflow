---
version: 2
name: 948304cf-dee8-4856-8eaa-26dc4ba154af-apache-hive-service-protocol-and-hook-abstraction-architecture-components-integrating-apache-hive-delegate-transport
description: "Apache Hive Service Protocol and Hook Abstraction Architecture: Components Integrating Apache Hive Delegate Transport"
metadata:
  actual:
    adr_id: 948304cf-dee8-4856-8eaa-26dc4ba154af
    status: accepted
    candidate_group_id: bcea2817-b577-40a0-9cba-f6115ca9e4f7
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/**
---

# Apache Hive Service Protocol and Hook Abstraction Architecture: Components Integrating Apache Hive Delegate Transport

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/**`

## Context

- External interactions with Apache Hive span distinct communication interfaces including Thrift Metastore RPCs, HiveServer2 query services, and Hive CLI execution environments.
- Direct embedding of client communication logic inside workflow tasks introduces coupling between scheduling state machines and external transport mechanisms.
- Workflow integration requires consistent configuration templating, credential injection, and connection identification across heterogeneous data transfer and sensing tasks.

## Problem Statement

External interactions with Apache Hive span multiple protocol interfaces—Thrift Metastore RPCs, HiveServer2, and Hive CLI—each with distinct connection semantics, serialization requirements, and failure modes. Without a unified structural protocol and hook abstraction layer, workflow operators and sensors directly embed transport-level details, resulting in inconsistent connection management, lack of lifecycle cancellation handling, and fragile data transfer pipelines.

## Decision

- **R-948304CF-001** MUST: Components integrating with Apache Hive MUST delegate all transport communication and external protocol interactions to dedicated hook abstractions rather than instantiating direct client calls inside task lifecycle methods.

## Policy Block

In scope:

- All provider operators, sensors, and transfer classes interacting with external Apache Hive services.
- Integration modules managing connection lifecycles for Hive Metastore, HiveServer2, or Hive CLI endpoints.

Out of scope:

- Internal workflow core orchestration engines and scheduler components.
- Provider operators and sensors interacting exclusively with non-Hive systems.

Exceptions:

- **EXC-25-001** Thrift client filter queries incur unacceptable query latency on deeply nested or non-indexed partition schemas.
  Approval: Architecture Review Board
  Documentation: Document indexing limitations and record the raw query schema rationale within the class documentation.

## Rationale

- Encapsulating protocol interactions within dedicated hook components isolates transport-level concerns and credential resolution from DAG scheduling semantics.
- Standardizing polling and execution protocols across sensors and operators enables consistent template rendering and workflow lifecycle management.
- Staging transfers through temporary files prevents memory exhaustion while facilitating schema and type translation between external relational engines and Hive text tables.

## Consequences

Positive:

- Decouples workflow task scheduling and lifecycle hooks from low-level communication protocols and transport drivers.
- Provides consistent connection resolution, credential handling, and templating across all operators and sensors.
- Standardizes cancellation propagation and resource cleanup across long-running external execution sessions.

Negative:

- Intermediate local file staging introduces disk I/O latency and temporary storage resource dependency during cross-system transfers.
- Maintaining multiple external connection abstractions across CLI, Thrift, and HiveServer2 increases API surface area and maintenance overhead.
- Thrift client partition filter limitations necessitate maintaining distinct direct database query pathways for subpartitioned schemas.

## Alternatives

- Direct protocol client instantiation within operator execution bodies (rejected)
  Rejected because: Couples task lifecycle state management to external client driver instances, preventing reusable connection pooling and hindering unit test isolation.
  When valid: One-off isolated integration scripts with non-reusable connection parameters.
- Unified single-protocol gateway abstraction (rejected)
  Rejected because: Fails to accommodate heterogenous environments requiring simultaneous access to CLI batch execution, Thrift Metastore RPCs, and HiveServer2 endpoints.
  When valid: Environments where all target infrastructure has standardized on a single unified RPC service endpoint.

## Risks

- Intermediate local disk exhaustion during large-scale transfer operator executions.
  Mitigation: Implement streaming temporary file handling and ensure guaranteed directory deletion upon task completion or failure.
  Owner: engineering team
- Thrift metastore query timeout on deeply nested or non-indexed partition filters.
  Mitigation: Provide fallback to named partition sensing or direct database metastore sensors when Thrift indexing is inadequate.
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
- External connections must be initialized via connection identifiers resolved through hook constructors rather than directly inside task logic.
- Operators managing remote long-running processes must implement termination handlers to signal process cancellation to remote servers.

## Continuation Context

Verify commands:

- Discover and execute the repository static analysis suite to verify that all operator and sensor classes adhere to protocol hook delegation and template field declarations.
- Discover and execute the provider test runner to validate partition sensing contracts, query template rendering, and file staging transfer routines.

Accept when:

- All operators and sensors instantiate external service communication exclusively through designated hook abstractions.
- Unit and integration test suites for transfer operators successfully stage and clean up local temporary files during data transfer executions.
- Partition sensors conform to the polling contract by returning boolean readiness statuses without raising unhandled protocol exceptions.

## Enforcement

- Verified by: Continuous integration automated test suites validating operator and sensor lifecycle contracts.
- Verified by: Static analysis rule enforcement verifying hook delegation and template field declarations.
- Verified by: Peer code reviews confirming external client abstractions and cancellation propagation logic.
- Violation handling: Tasks attempting direct transport or driver instantiation without hook abstractions are blocked in review.
- Violation handling: Static analysis failures must be resolved prior to integration into mainline branches.
- Exception process: Direct database querying exceptions require documented performance justification demonstrating Thrift API index limitations.
- Exception process: Architectural exceptions must receive formal approval from the review board prior to merging.
