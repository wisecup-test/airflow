---
version: 2
name: 458b4fb6-80fa-4bf1-8498-92e6250b5994-apache-drill-integration-via-sqlalchemy-drill-dialect-connection-uri-construction-get-database-url
description: "Apache Drill Integration via SQLAlchemy-Drill Dialect: Connection Uri Construction Get Database Url"
metadata:
  actual:
    adr_id: 458b4fb6-80fa-4bf1-8498-92e6250b5994
    status: accepted
    candidate_group_id: e2d14d2c-0f5d-45d4-bdf8-32c9e5e998d0
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via SQLAlchemy-Drill Dialect: Connection Uri Construction Get Database Url

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/hooks/**`

## Context

- Integration with Apache Drill requires establishing database connections through the sqlalchemy-drill dialect driver and managing engine lifecycle via SQLAlchemy create_engine.
- The DbApiHook abstraction expects standard relational database operations, including autocommit configuration and row-level insert statements.
- Apache Drill acts as a schema-free distributed query engine that does not support transactional commit semantics or traditional SQL insert operations.
- Connection parameters such as dialect driver and storage plugin must be dynamically extracted from connection metadata extras with defined fallbacks.

## Problem Statement

Standard database hook interfaces assume transactional, write-capable relational backends. When integrating query-only distributed processing engines such as Apache Drill through DbApiHook, exposing transaction management or insert operations risks runtime failures or misleading caller expectations. The system requires a consistent mechanism to bridge connection configuration to SQLAlchemy-Drill while strictly preventing unsupported transactional and mutation operations.

## Decision

- **R-458B4FB6-001** MUST: Connection URI construction in get_uri and database URL resolution in get_conn MUST extract the dialect driver and storage plugin configurations from connection metadata extras, defaulting to dialect driver drill+sadrill and storage plugin dfs when omitted.

## Policy Block

In scope:

- Internal database hook implementations bridging Apache Drill connectivity
- SQLAlchemy engine and raw connection lifecycle management within query hooks

Out of scope:

- Transactional relational database hooks supporting native insert and commit operations
- Non-SQL external service client integrations

## Rationale

- Inheriting from DbApiHook allows DrillHook to fit seamlessly into the broader SQL hook ecosystem, providing familiar interface contracts for query execution.
- Explicitly raising NotImplementedError for set_autocommit and insert_rows prevents silent failures or invalid assumptions regarding Drill transaction support and write capabilities.
- Constructing database URLs dynamically from connection metadata extras enables flexibility in selecting specific sqlalchemy-drill dialect drivers and storage plugins across varied deployments.

## Consequences

Positive:

- Standardizes Apache Drill connectivity through the established DbApiHook interface pattern.
- Prevents runtime data inconsistencies by failing fast with NotImplementedError on unsupported transactional and insertion operations.
- Enables configurable storage plugin and dialect driver routing without requiring code modifications.

Negative:

- Incomplete conformance with the DbApiHook contract requires callers to handle NotImplementedError when invoking generic batch write or transaction routines.
- Requires static type checking overrides due to divergent return type semantics on overridden base methods.

## Alternatives

- Implement a standalone client hook decoupled from DbApiHook (rejected)
  Rejected because: Omits base SQL hook integration benefits, breaking interoperability with generic SQL workflows and common connection handling mechanisms.
  When valid: When engine operations do not require SQL execution abstractions or compatibility with standard SQL workflow interfaces.
- Silently ignore autocommit and insert operations as no-op implementations (rejected)
  Rejected because: Masks unsupported operations, misleading downstream workflows into assuming successful transaction management and data persistence.
  When valid: Never, as masking write failures violates data integrity and predictable interface contracts.

## Risks

- Generic workflow components expecting standard DbApiHook write semantics may fail unexpectedly when invoking insert_rows.
  Mitigation: Document unsupported methods clearly and validate that downstream tasks only execute read queries against Drill connections.
  Owner: engineering team
- Mismatched sqlalchemy-drill driver configurations in connection extras could result in failed engine instantiation.
  Mitigation: Provide fallback default values for dialect driver and storage plugin, validating connection strings prior to engine initialization.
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
- When subclassing database hook base classes for non-transactional engines, override mutative methods to raise explicit exceptions rather than leaving default implementations.
- Sanitize and validate constructed database connection strings to prevent illegal delimiter injection before passing them to the engine factory.

## Continuation Context

Verify commands:

- Discover and run the project static type analysis suite to ensure contract compliance.
- Discover and execute unit tests targeting hook connection generation and exception propagation.

Accept when:

- Static type analysis passes without unresolved type contract violations.
- Unit tests verify that get_conn returns an engine connection and mutative methods raise NotImplementedError.

## Enforcement

- Verified by: Automated continuous integration pipeline running test suites and static analysis
- Verified by: Peer code review verification during pull request evaluations
- Violation handling: Pull requests introducing unhandled base class method violations or missing dialect validations will be blocked from merging until corrected.
- Exception process: Exceptions must be submitted via architectural review with documented rationale for custom query engine hook contracts.
