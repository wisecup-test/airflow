---
version: 2
name: 58cf6c6f-7ae2-4ed8-923f-121d30d958f7-apache-hive-provider-public-api-integration-contracts-external-integration-components-interacting-apache-hive
description: "Apache Hive Provider Public API Integration Contracts: External Integration Components Interacting Apache Hive"
metadata:
  actual:
    adr_id: 58cf6c6f-7ae2-4ed8-923f-121d30d958f7
    status: accepted
    candidate_group_id: 9c163d14-2a87-47a5-b633-0461648e2432
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Apache Hive Provider Public API Integration Contracts: External Integration Components Interacting Apache Hive

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Provider modules integrating with external data warehouse services require structured, predictable public interfaces for task execution and dependency sensing.
- Orchestration workflows demand declarative parameter templating and dynamic rendering tied to scheduling context rather than hard-coded execution values.
- Data transfers across heterogeneous database engines require isolated staging, cursor metadata inspection, and schema type mapping to prevent data corruption.

## Problem Statement

Integrating external big data warehouse services directly within workflow pipelines risks operational fragility, code duplication, and inconsistent execution semantics if integration components do not enforce standardized public interface contracts, separated client hook boundaries, and declarative templating.

## Decision

- **R-58CF6C6F-001** MUST: All external integration components interacting with Apache Hive services MUST implement public operator or sensor contracts by subclassing BaseOperator or BaseSensorOperator and exposing standardized execution lifecycle methods.

## Policy Block

In scope:

- Public operators, sensors, and transfer classes implementing integration with external Apache Hive instances and related data stores.
- Lifecycle methods responsible for task execution, partition sensing, and bidirectional dataset transfer.

Out of scope:

- Internal utility functions, packaging metadata scripts, and environment compatibility helpers that do not expose workflow tasks.
- Underlying client hook implementations that manage low-level network communication.

Exceptions:

- **EXC-25-001** Lightweight macro helpers or utility plugins that provide templating functions without managing task execution lifecycles.
  Approval: Provider Integration Architecture Reviewers
  Documentation: Provider interface documentation and macro reference catalog.

## Rationale

- Subclassing standard orchestration primitives ensures consistent error handling, logging, task state progression, and scheduler coordination across all provider tasks.
- Separating network transport, credential retrieval, and client initialization into dedicated hooks isolates infrastructure protocols from DAG authoring interfaces.
- Declarative templating enables dynamic partition expression resolution and contextual parameter interpolation at scheduled runtime without manual string formatting.

## Consequences

Positive:

- Establishes consistent, predictable public interface contracts across data warehouse sensors, operators, and cross-system transfers.
- Enables uniform runtime parameterization and templating across workflow scheduling cycles.
- Decouples orchestration execution lifecycles from remote client connections, transport protocols, and authentication management.

Negative:

- Requires boilerplate subclassing and dual-layer maintenance across operators and client hooks.
- Intermediate file staging during cross-system transfers introduces local disk I/O and temporary storage overhead.
- Manual type mapping functions require active maintenance as underlying database engines evolve their type systems.

## Alternatives

- Direct client driver invocation within operator execution methods (rejected)
  Rejected because: Coupling client transport protocols and session lifecycle directly inside operator execution bypasses centralized connection management, impedes mocking, and breaks testability.
  When valid: Valid only for minimal self-contained proof-of-concept scripts operating outside orchestrated provider frameworks.
- Ad-hoc unstructured parameter interpolation via string formatting (rejected)
  Rejected because: Bypasses engine-level parameter rendering, rendering engines, and auditability while increasing vulnerability to query injection.
  When valid: Valid only for static unchanging queries with zero dynamic parameterization requirements.

## Risks

- Intermediate local file staging in transfer operators may exhaust worker disk space during high-volume dataset transfers.
  Mitigation: Implement streaming or chunked export mechanisms and configure disk threshold monitoring for large-scale operations.
  Owner: Data Platform Engineering
- Mismatched type mappings between source database cursors and data warehouse schemas can lead to runtime data truncation or casting errors.
  Mitigation: Define explicit fallback data types and implement comprehensive test matrices across supported database engine types.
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
- Construct transfer operations using temporary local staging with deterministic cleanup blocks to prevent residual disk consumption.
- Maintain comprehensive type conversion mappings between source relational cursors and target data warehouse column specifications.
- Ensure sensor polling logic evaluates partition presence without generating non-indexed metadata queries against remote catalogs.

## Continuation Context

Verify commands:

- Discover and execute the project test runner for provider integration test suites.
- Discover and execute the repository static analysis tools to verify public interface contract signatures.
- Discover and execute the code style and contract verification suites across all provider operator and sensor implementations.

Accept when:

- All unit and integration test suites for provider operators, sensors, and transfer modules pass successfully without regression.
- Static contract analysis confirms all public integration classes define required lifecycle methods and template field attributes.
- Schema conversion and type mapping functions produce valid target data structures without unhandled data type exceptions.

## Enforcement

- Verified by: Automated test suites validating operator and sensor lifecycle adherence during continuous integration.
- Verified by: Static type checking and interface contract validation across all exposed provider classes.
- Verified by: Peer code review ensuring hook separation and declarative template field definitions for new integrations.
- Violation handling: Rejection of pull requests containing direct client driver calls or missing template field declarations.
- Violation handling: Static analysis failure flags raised for undeclared templated properties or unhandled schema types.
- Violation handling: Blocking builds when public interface signatures violate base operator or sensor contract structures.
- Exception process: Submit an architectural change request detailing client constraints that prevent hook delegation or standard lifecycle implementation.
- Exception process: Obtain approval from the provider integration review committee before merging non-standard interface contracts.
- Exception process: Document all custom execution lifecycles and parameter handling behaviors in the public interface documentation.
