---
version: 2
name: 729147f9-d559-4612-aab0-fd2adbff7251-sqlalchemy-engine-connection-management-for-drillhook-before-writing-modifying-code-that-integrates
description: "SQLAlchemy Engine Connection Management for DrillHook: Before Writing Modifying Code That Integrates"
metadata:
  actual:
    adr_id: 729147f9-d559-4612-aab0-fd2adbff7251
    status: accepted
    candidate_group_id: 9af64b92-6417-458a-8044-322fd3b851dc
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# SQLAlchemy Engine Connection Management for DrillHook: Before Writing Modifying Code That Integrates

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/hooks/**`

## Context

- The data orchestration framework provides unified database connectivity through a base DbApiHook interface that expects standard database interface behaviors.
- Apache Drill operates as a distributed query engine that lacks traditional transaction controls and does not support standard row-level insert operations.
- SQLAlchemy provides dialect drivers and engine connection abstractions, enabling standardized connection pooling and raw connection access for distributed query engines.
- The database hook must expose connection capabilities while explicitly rejecting unsupported transactional and mutation operations to prevent silent execution anomalies.

## Problem Statement

Integrating a distributed query engine with a unified database hook interface requires mapping connection parameters to dialect drivers while properly handling features that the underlying engine does not support. Attempting to execute autocommit configuration or row insertion against engines that do not support transactions or mutation statements can lead to runtime corruption or false success indications unless explicitly governed.

## Decision

- **R-729147F9-001** MUST: Before writing or modifying code that integrates with the database engine library, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility against the official documentation for that version.

## Policy Block

In scope:

- Database hook implementations connecting to external distributed SQL engines via SQLAlchemy dialect drivers.
- Components subclassing DbApiHook that interface with query engines lacking native transaction or mutation semantics.

Out of scope:

- Database hooks connecting to standard relational database management systems supporting native ACID transactions and standard INSERT statements.
- Data client integrations that do not utilize SQLAlchemy dialect adapters.

## Rationale

- Adopting the SQLAlchemy engine factory and raw connection abstraction provides uniform connection lifecycle management and dialect-based query execution across varied storage plugins.
- Raising explicit NotImplementedError exceptions for unsupported operations such as set_autocommit and insert_rows prevents callers from assuming transaction guarantees or mutation persistence that the engine cannot provide.
- Validating connection URLs to prohibit query parameters prevents configuration injection and ensures storage plugin routing remains deterministic.

## Consequences

Positive:

- Consistent connection creation and dialect integration through standardized SQLAlchemy engine management.
- Explicit failure semantics when unsupported transactional or data-mutation operations are invoked.
- Protection against connection string query parameter injection.

Negative:

- Subclass method signatures require type-checker overrides where base class return types conflict with intentional exceptions.
- Callers relying on generic DbApiHook insert_rows capabilities cannot use this hook for data ingestion workflows.

## Alternatives

- Implement silent no-op stubs for set_autocommit and insert_rows (rejected)
  Rejected because: Silent no-ops conceal the absence of transactional guarantees and mutation capabilities, leading to unexpected data loss or incorrect orchestration logic.
  When valid: Only when interface consumers require strict method execution without raising exceptions and can independently verify operation outcomes.
- Direct REST API client implementation without SQLAlchemy dialect (rejected)
  Rejected because: Bypassing the SQLAlchemy dialect eliminates standard raw connection pooling, connection metadata handling, and ecosystem compatibility provided by DbApiHook.
  When valid: When operating in minimal execution environments where SQLAlchemy and dialect dependencies cannot be installed.

## Risks

- Upstream changes in the base hook class signature could conflict with overridden methods raising NotImplementedError.
  Mitigation: Run continuous static analysis and contract tests against base hook interfaces during dependency updates.
  Owner: database integrations team
- Invalid dialect driver or storage plugin extra configurations could result in engine instantiation failures at runtime.
  Mitigation: Provide safe defaults for dialect drivers and storage plugins while validating URL construction prior to engine initialization.
  Owner: database integrations team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Construct the database engine connection string using format-specified dialect drivers, authentication credentials, network host and port coordinates, and target storage plugins before invoking the engine factory.
- Ensure type-checking ignores or compatibility annotations are applied when overriding base class hook methods whose base return signatures differ from the intentional NotImplementedError raises.

## Continuation Context

Verify commands:

- Discover and run the project test runner configured in repository manifests to execute the database hook unit test suite.
- Discover and run the project type checking and static analysis utilities configured in repository manifests to verify method signature compatibility.

Accept when:

- All unit tests verifying connection string construction, engine creation, raw connection retrieval, and exception handling pass without error.
- Static type analysis confirms that hook method signatures adhere to the base interface contracts without unhandled type mismatches.

## Enforcement

- Verified by: Automated unit test execution validating connection URL synthesis and exception raising for unsupported methods.
- Verified by: Static type analysis and linting checks executed across all hook implementations.
- Verified by: Peer code review for any modifications to database hook interfaces and connection handling.
- Violation handling: Pull requests introducing silent failure modes or unvalidated connection URLs must be blocked during code review.
- Violation handling: Test failures in hook contract verification must fail continuous integration pipelines.
- Exception process: Proposed exceptions must be submitted via architectural change request detailing why alternate connection patterns or stubbing behaviors are required.
- Exception process: Approval from database integration maintainers is mandatory before merging any deviation from base hook contracts.
