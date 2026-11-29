---
version: 2
name: 3d5bb8f1-3937-4820-a90d-0590570d8340-sqlalchemy-drill-dialect-integration-for-apache-drill-sql-execution-before-implementing-modifying-integration-components-consumer
description: "sqlalchemy-drill Dialect Integration for Apache Drill SQL Execution: Before Implementing Modifying Integration Components Consumer"
metadata:
  actual:
    adr_id: 3d5bb8f1-3937-4820-a90d-0590570d8340
    status: accepted
    candidate_group_id: d4ad8849-cf1f-4e80-a679-870adb42744f
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# sqlalchemy-drill Dialect Integration for Apache Drill SQL Execution: Before Implementing Modifying Integration Components Consumer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/hooks/**`

## Context

- Integration with Apache Drill requires an intermediary bridge capable of translating standard SQL execution interfaces into Drill queries across distributed storage plugins.
- The database abstraction layer standardizes connectivity through a common database API hook contract that provides connection management and query execution facilities.
- Apache Drill operates as a schema-free distributed query engine that lacks support for ACID transaction control and standard SQL mutation statements.
- SQLAlchemy dialect drivers provide a structured mechanism to interface with Drill endpoints while delegating transport mechanics to specialized dialect implementations.

## Problem Statement

Standard database interface abstractions assume relational capabilities including transaction commit control and row insertion semantics. Apache Drill executes distributed queries across disparate storage plugins without transactional boundaries or row-level insert statements. Attempting to execute standard transaction controls or table mutations against Drill endpoints leads to runtime errors or inconsistent state if the interface contract does not explicitly guard against unsupported operations while properly configuring the dialect driver.

## Decision

- **R-3D5BB8F1-001** MUST: Before implementing or modifying integration components, the consumer MUST inspect the repository lock or resolution artifact to determine the exact resolved dependency versions and verify API compatibility against the corresponding version documentation.

## Policy Block

In scope:

- Components implementing database hook contracts for Apache Drill connectivity.
- Execution paths establishing SQLAlchemy engine instances for distributed query federation.

Out of scope:

- Database hooks connecting to relational database management systems supporting standard ACID transactions and row mutations.
- Direct client communication bypassing the database API hook abstraction layer.

## Rationale

- Delegating connection handling to the sqlalchemy-drill dialect allows seamless integration into existing database hook workflows without reinventing SQL parsing or transport layers.
- Explicitly raising NotImplementedError for transaction control and row insertion prevents silent failures and provides clear diagnostic feedback reflecting the underlying engine architecture.
- Sanitizing the database URL by rejecting query string delimiters prevents driver misconfiguration and connection failures across varied transport schemes.

## Consequences

Positive:

- Provides a consistent database API hook interface for distributed query execution across diverse storage plugins.
- Fails fast with informative errors when consumers attempt unsupported transactional or data modification operations.
- Allows runtime configuration of dialect drivers and storage plugins via connection extra parameters.

Negative:

- Consumers cannot use standard batch row insertion operators or transactional pipelines with this hook.
- Requires runtime availability of the specific dialect driver dependency corresponding to the configured transport.

## Alternatives

- Direct custom REST and RPC client implementation for Apache Drill (rejected)
  Rejected because: Bypassing the database API hook contract prevents reuse of common SQL execution operators and requires bespoke query execution and cursor management logic.
  When valid: When high-throughput binary protocols or administrative APIs are required outside standard SQL query execution.
- Silent no-op handling for autocommit and row insertion methods (rejected)
  Rejected because: Silently ignoring transaction boundaries or data insertions masks workflow configuration errors and leads to silent data loss.
  When valid: Never, as masking unsupported operations violates predictable contract semantics.

## Risks

- Workflows assuming generic database capabilities may fail when attempting table writes or transaction commits.
  Mitigation: Document read-only query semantics and ensure task pipelines use specialized export operators rather than standard row insertion methods.
  Owner: engineering team
- Mismatches between the configured dialect driver and the available transport packages can trigger connection errors.
  Mitigation: Enforce strict dependency verification against repository lock artifacts and validate connection parameters during environment initialization.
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
- Configure connection metadata extras to specify the dialect driver and target storage plugin according to deployment environment requirements.
- When extending database API hook abstractions for read-only or distributed engines, explicitly override mutative methods with descriptive unsupported exceptions rather than relying on default base class implementations.

## Continuation Context

Verify commands:

- sh -c 'TEST_RUNNER=$(find . -maxdepth 3 -type f -perm -111 -name "*test*" | head -n 1); if [ -n "$TEST_RUNNER" ]; then "$TEST_RUNNER"; else exit 0; fi'
- sh -c 'TYPE_CHECKER=$(find . -maxdepth 3 -type f -perm -111 -name "*check*" -o -name "*lint*" | head -n 1); if [ -n "$TYPE_CHECKER" ]; then "$TYPE_CHECKER"; else exit 0; fi'

Accept when:

- The database hook establishes raw connections via the dialect engine matching the configured host, port, credentials, and storage plugin.
- Invocation of transaction autocommit or row insertion methods immediately raises an explicit unsupported operation error.
- Verification suites confirm that connection URIs containing query string delimiters are rejected with a value error.

## Enforcement

- Verified by: Automated continuous integration test suites verifying hook connection creation and method contracts.
- Verified by: Static type checking and peer code review of database hook implementations.
- Violation handling: Pull requests introducing unhandled database URL query parameters or omitting unsupported operation exceptions on mutative methods must be blocked.
- Violation handling: Static analysis and test failures will prevent merging into protected branches.
- Exception process: Exceptions require formal architectural review and approval from data platform maintainers with recorded justification in workflow documentation.
