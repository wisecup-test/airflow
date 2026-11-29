---
version: 2
name: b3ab38a5-93ba-40cb-b12f-ff8c6be433e1-sqlalchemy-drill-dialect-integration-for-drillhook-drillhook-raise-notimplementederror-set-autocommit-insert
description: "sqlalchemy-drill Dialect Integration for DrillHook: Drillhook Raise Notimplementederror Set Autocommit Insert"
metadata:
  actual:
    adr_id: b3ab38a5-93ba-40cb-b12f-ff8c6be433e1
    status: accepted
    candidate_group_id: f6bd60bd-87ec-47be-b681-fe3c09b5f3c5
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/**
---

# sqlalchemy-drill Dialect Integration for DrillHook: Drillhook Raise Notimplementederror Set Autocommit Insert

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/**`

## Context

- Apache Drill operates as a distributed, schema-free SQL query engine designed for analytical queries across diverse data stores without supporting transactional mutations or standard row insertions.
- Airflow relies on the standardized DbApiHook interface to provide uniform database interactions, requiring specialized query engines to conform to common connection management conventions.
- Integrating Apache Drill through sqlalchemy-drill allows the reuse of standard SQLAlchemy engine abstractions and connection pooling while requiring explicit handling of unsupported database operations.
- Provider discovery mechanisms require standardized metadata discovery functions to advertise connection types and hooks to the core orchestration platform.

## Problem Statement

Standard database hook abstractions assume underlying data sources support relational primitives such as transactions and row insertions. Integrating analytical query engines like Apache Drill into the unified database hook interface requires adapting connection management and URI resolution via sqlalchemy-drill while explicitly preventing calls to unsupported transactional and mutation methods.

## Decision

- **R-B3AB38A5-001** MUST: DrillHook MUST raise NotImplementedError in set_autocommit and insert_rows to signal the absence of transactional and row-level insertion semantics.

## Policy Block

In scope:

- Provider implementations integrating Apache Drill as an external data engine.
- Hook implementations extending DbApiHook for non-transactional analytical query engines.

Out of scope:

- Hooks connecting to traditional relational databases with full transactional ACID and INSERT capabilities.
- Non-relational data source connectors that do not implement DbApiHook.

## Rationale

- Subclassing DbApiHook ensures DrillHook adheres to standard connection lifecycle interfaces, enabling seamless reuse of existing SQL operators and connection management.
- Employing sqlalchemy-drill dialect engines standardizes connection URL construction across diverse storage plugins and communication drivers.
- Explicitly raising NotImplementedError for set_autocommit and insert_rows prevents silent failures and halts execution when transactional or row-insert operations are requested on Apache Drill.

## Consequences

Positive:

- Provides a uniform developer interface consistent with other relational database hooks in the orchestration framework.
- Centralizes connection URI generation and authentication parsing through established SQLAlchemy engine constructs.
- Fails fast with informative exceptions when non-transactional engines are subjected to unsupported write or transaction operations.

Negative:

- Leads to runtime exceptions if generic workflows attempt to invoke autocommit or insert operations without verifying engine capabilities.
- Requires type-checking suppression or special handling due to signature mismatches where parent methods define None return types.

## Alternatives

- Implement a bespoke standalone connection hook without subclassing DbApiHook (rejected)
  Rejected because: Breaks architectural consistency across database hooks and prevents common SQL execution operators from reusing the connection
  When valid: When an external service does not provide a SQL query interface or compatible client library
- Silently ignore transactional and insert requests without raising exceptions (rejected)
  Rejected because: Violates the principle of least astonishment and risks masked data loss or workflow misconceptions regarding transaction state
  When valid: When downstream systems explicitly require non-blocking dummy operations for compatibility

## Risks

- Workflow authors may assume standard database mutation operations succeed, leading to runtime failures during pipeline execution
  Mitigation: Document unsupported operations clearly in provider documentation and raise descriptive NotImplementedError messages
  Owner: Provider Integration Team
- Dialect driver incompatibility between sqlalchemy-drill and varying versions of external query engines
  Mitigation: Verify resolved dependency versions against project dependency manifests and validate connection string configurations
  Owner: Data Platform Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure database connection parameters using connection extras for dialect driver selection and target storage plugin resolution.
- Ensure static typing configuration accommodates NotImplementedError return types on overridden hook methods where the parent interface expects None.

## Continuation Context

Verify commands:

- Discover and execute the repository unit test suite targeting the Apache Drill hook implementation to verify engine initialization and contract compatibility.
- Run the project static type analysis tool across provider packages to ensure method signature compliance and exception handling contracts are fulfilled.

Accept when:

- Unit tests confirm DrillHook establishes raw connections using sqlalchemy-drill engines and raises NotImplementedError for set_autocommit and insert_rows.
- Static type analysis passes without unresolved type errors across provider hook modules.
- Provider metadata registration successfully exposes connection types and hook bindings.

## Enforcement

- Verified by: Automated continuous integration test suites executing hook contract test cases.
- Verified by: Static analysis checks verifying interface compliance and type safety across provider packages.
- Verified by: Architectural and code reviews on pull requests modifying provider connection hooks.
- Violation handling: Pull requests failing contract compliance tests or static analysis will be blocked from merging.
- Violation handling: Uncontracted modifications to hook methods without explicit exception handling will require code remediation.
- Exception process: Any architectural deviation from DbApiHook contract patterns requires submission and review by provider integration maintainers.
