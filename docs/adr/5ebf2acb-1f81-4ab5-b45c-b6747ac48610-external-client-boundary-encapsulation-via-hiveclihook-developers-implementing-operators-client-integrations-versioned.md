---
version: 2
name: 5ebf2acb-1f81-4ab5-b45c-b6747ac48610-external-client-boundary-encapsulation-via-hiveclihook-developers-implementing-operators-client-integrations-versioned
description: "External Client Boundary Encapsulation via HiveCliHook: Developers Implementing Operators Client Integrations Versioned"
metadata:
  actual:
    adr_id: 5ebf2acb-1f81-4ab5-b45c-b6747ac48610
    status: accepted
    candidate_group_id: 174a5221-0d2c-41ee-aa9a-1b3d32a06db2
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# External Client Boundary Encapsulation via HiveCliHook: Developers Implementing Operators Client Integrations Versioned

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Execution and transfer operators interfacing with external data warehouse services require consistent isolation from operating system subprocesses, transport protocol details, and security negotiation.
- Direct invocation of external command-line interfaces from operators tightly couples task orchestration workflows to execution environment binaries, authentication flags, and error parsing.
- Inter-database transfer workflows require schema translation between source relational database metadata and destination data warehouse type definitions before staging tabular data into storage.
- A standardized internal client hook abstraction isolates connection resolution, temporary file handling, credential injection, and command invocation behind a stable API boundary.

## Problem Statement

Operators that manage data execution and cross-database transfers need to invoke external warehouse command-line clients without entangling operator business logic with low-level process management, connection configuration, temporary staging file lifecycles, and backend-specific type mapping. Without a dedicated internal client hook boundary, individual operators duplicate connection deserialization, authentication parameter assembly, subprocess lifecycle management, and schema generation logic, leading to inconsistent security enforcement and error handling.

## Decision

- **R-5EBF2ACB-001** MUST: Developers implementing operators or client integrations with versioned external dependencies MUST inspect the project lock artifact to verify the exact resolved version and validate that referenced APIs exist in documentation for that version prior to implementation.

## Policy Block

In scope:

- All operators, sensors, and transfer components within the provider package that execute queries or load data into Hive services.
- Internal client hook modules responsible for managing Hive client sessions, connection parameters, and process lifecycles.

Out of scope:

- Operators interacting with distinct non-Hive database engines that maintain their own specialized client hook implementations.
- Operators communicating with Hive solely through high-level remote REST service endpoints without command-line client requirements.

## Rationale

- Encapsulating command preparation and process execution within HiveCliHook separates orchestration logic from client process lifecycle management and environment configuration.
- Enforcing a dedicated type mapping method in transfer operators prevents schema drift and data corruption when translating source relational metadata into Hive table definitions.
- Isolating credential retrieval, connection parameters, and security negotiation inside the client hook ensures centralized auditing and consistent authentication enforcement across all operators.
- Managing file staging lifecycles within hook methods prevents local filesystem leakage and ensures predictable temporary storage cleanup.

## Consequences

Positive:

- Centralizes connection parameter extraction, authentication logic, and process execution in a single client hook abstraction.
- Eliminates duplicate subprocess execution and error parsing logic across multiple data transfer and execution operators.
- Provides deterministic type translation from heterogeneous database systems into valid Hive table schemas.
- Ensures consistent staging file isolation and automatic cleanup during batch ingest operations.

Negative:

- Requires transfer operators to maintain and update custom type mapping dictionaries for each supported source database.
- Local file staging introduces intermediate disk input and output overhead before data reaches the target warehouse.
- Subprocess-based client execution adds process startup overhead compared to persistent direct socket connections.

## Alternatives

- Direct subprocess invocation within individual operators without a centralized hook class (rejected)
  Rejected because: Leads to code duplication across operators, inconsistent credential handling, fragmented error parsing, and scattered process management.
  When valid: Only in standalone single-purpose utility scripts that have no dependencies on shared connection configurations or execution frameworks.
- Pure socket-based driver client implementation within operators bypassing command-line clients (rejected)
  Rejected because: Requires distributing heavy native client dependencies and complex network session management into worker execution environments where external client tools are already provisioned.
  When valid: In environments where external client binaries cannot be installed and lightweight direct network protocol access is mandatory.

## Risks

- Incomplete or inaccurate type mapping between source relational databases and Hive can lead to data truncation or ingestion failures.
  Mitigation: Establish fallback string type defaults and validate schema definitions against source column descriptions before issuing table creation statements.
  Owner: engineering team
- Temporary staging files generated during bulk data export could exhaust local disk space if large result sets are extracted without volume limits.
  Mitigation: Recommend staging large data transfers in temporary staging tables or utilizing remote direct load mechanisms for high-volume datasets.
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
- Operators requiring Hive client capabilities should instantiate HiveCliHook via cached property access, passing relevant connection parameters and execution properties.
- Transfer operators should implement class-level type mapping functions returning uppercase Hive data type names and defaulting unmapped types to standard string representations.

## Continuation Context

Verify commands:

- Discover and run the project test runner for unit test suites covering client hook execution, operator lifecycle, and type mapping logic.
- Discover and execute the project static type checker and code quality linter to verify hook and operator interface compliance.

Accept when:

- All unit tests exercising HiveCliHook command assembly, temporary file management, and operator type mapping pass without errors.
- Static type analysis and linting checks succeed with zero type or structural contract violations across provider modules.

## Enforcement

- Verified by: Automated test suites executed in continuous integration pipelines verifying client hook invocations and type mapping contracts.
- Verified by: Mandatory architectural code reviews verifying that new operators do not bypass HiveCliHook for external client interactions.
- Violation handling: Pull requests attempting direct subprocess execution or bypassing HiveCliHook for Hive interactions will be rejected during code review.
- Violation handling: Static analysis and test failures blocking continuous integration will prevent merging non-compliant operator implementations.
- Exception process: Exceptions require documented architectural approval and submission of an alternative design record demonstrating why HiveCliHook is insufficient for the integration use case.
