---
version: 2
name: 5fe39273-70be-47e5-a1b5-b386f2822dac-apache-hive-provider-hook-and-operator-abstraction-architecture-delegate-interactions-apache-hive-through-dedicated
description: "Apache Hive Provider Hook and Operator Abstraction Architecture: Delegate Interactions Apache Hive Through Dedicated"
metadata:
  actual:
    adr_id: 5fe39273-70be-47e5-a1b5-b386f2822dac
    status: accepted
    candidate_group_id: 79739e37-7c09-4235-854d-30c21dc8c405
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Hook and Operator Abstraction Architecture: Delegate Interactions Apache Hive Through Dedicated

Date: 2025-05-14
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Workflow tasks interacting with Apache Hive require coordination across multiple distinct protocols, including Thrift metastore services, HiveServer2 execution endpoints, and Hive CLI binaries.
- Direct embedding of network client connections, credentials, and data transfer streaming within task classes results in code duplication and poor lifecycle management.
- Transferring datasets between relational databases and Hive requires resilient intermediate staging and schema type conversion to avoid worker memory saturation.

## Problem Statement

Coordinating Apache Hive data warehouse operations within workflow tasks introduces complexity across authentication, connection pooling, disparate service protocols, and heterogeneous data type conversion. Lacking an architectural abstraction layer results in inconsistent connection management, memory exhaustion during transfers, and tight coupling between workflow scheduling and Hive transport drivers.

## Decision

- **R-5FE39273-001** MUST: MUST delegate all interactions with Apache Hive through dedicated Hive hook abstractions rather than embedding client connection management, CLI invocations, or Thrift protocols directly inside task execution bodies.

## Policy Block

In scope:

- Operators, sensors, and transfer modules coordinating execution or data movement with Apache Hive.
- Components managing Hive partition polling, HQL query dispatch, and table statistics collection.

Out of scope:

- Workflows interacting exclusively with non-Hive distributed analytical engines.
- Direct interactive client sessions outside the workflow orchestration framework.

Exceptions:

- **EXC-20-001** Metastore Thrift queries fail to leverage partition indexes on deeply subpartitioned tables, requiring direct relational metastore queries.
  Approval: Data Platform Architecture Lead
  Documentation: Document the query structure and indexing rationale directly within the sensor implementation.

## Rationale

- Evidence demonstrates that sensors, operators, and transfer components consistently delegate connection instantiation and execution to dedicated Hive hooks, enforcing separation of concerns.
- Transfer operators between relational stores and Hive standardize on intermediate file staging and schema conversion to ensure safe data movement without worker memory overflow.
- Partition sensors encapsulate Thrift metastore client communication or optimized relational SQL queries behind standardized polling interfaces.

## Consequences

Positive:

- Separates workflow task scheduling and status tracking from client connection lifecycle management.
- Enables secure, centralized connection credential resolution via connection identifiers.
- Supports reliable cross-system transfers through streaming temporary staging with explicit data type mapping.

Negative:

- Intermediate file staging introduces disk I/O latency and requires local scratch space management during data movement.
- Multiple hook variants (CLI, HiveServer2, Metastore) increase developer cognitive load when selecting the appropriate connection interface.

## Alternatives

- Direct Client Instantiation in Operators (rejected)
  Rejected because: Couples task scheduling logic tightly to client socket lifecycles, authentication negotiation, and metastore protocol variations, preventing unified connection management.
  When valid: Single-script utility tasks that do not integrate into an orchestrated workflow framework.
- Direct Memory Buffering for Bulk Transfers (rejected)
  Rejected because: Causes worker memory exhaustion when transferring large query result sets between disparate database systems.
  When valid: Low-volume metadata transfers where row count is guaranteed to remain trivial.

## Risks

- Local worker disk exhaustion during high-volume intermediate file staging.
  Mitigation: Enforce context-managed temporary file handlers and configure dedicated scratch disk volumes on execution workers.
  Owner: engineering team
- Schema data type mismatches when mapping between external relational types and Hive types.
  Mitigation: Provide explicit type mapping routines and comprehensive integration testing across supported dialect conversions.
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
- Ensure all temporary file allocations utilize automated cleanup context managers to prevent orphaned disk allocations on worker nodes.
- Select the appropriate hook variant based on protocol requirements: metastore Thrift hooks for metadata queries, HiveServer2 hooks for JDBC/ODBC query execution, and CLI hooks for batch script execution.

## Continuation Context

Verify commands:

- Discover and execute the project test runner targeted at the Hive provider integration test suite.
- Discover the static analysis and linting script in the repository to verify compliance with hook abstraction rules.

Accept when:

- All provider sensor and operator tests pass using mock or live hook connections without direct socket or driver instantiations in operator classes.
- Static verification scripts confirm that all external client communication is mediated through hook abstractions.
- Transfer operations clean up temporary staging buffers upon task completion or failure.

## Enforcement

- Verified by: Automated test suites executing mock and integration checks against provider operators and hooks.
- Verified by: Static analysis rules verifying separation between operator logic and protocol client instantiation.
- Verified by: Peer code review across all provider module pull requests.
- Violation handling: Pull requests introducing direct connection or driver management within operators will be blocked in CI.
- Violation handling: Violations identified in existing code will be tracked as technical debt and refactored into dedicated hooks.
- Exception process: Submit an architectural deviation request outlining why existing hook abstractions or staging mechanisms cannot support the workload.
- Exception process: Obtain approval from the data platform architecture lead before introducing custom client handling.
