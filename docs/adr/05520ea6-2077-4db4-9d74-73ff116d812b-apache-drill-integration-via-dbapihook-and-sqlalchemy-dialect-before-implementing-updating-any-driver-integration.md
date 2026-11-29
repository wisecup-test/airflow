---
version: 2
name: 05520ea6-2077-4db4-9d74-73ff116d812b-apache-drill-integration-via-dbapihook-and-sqlalchemy-dialect-before-implementing-updating-any-driver-integration
description: "Apache Drill Integration via DbApiHook and SQLAlchemy Dialect: Before Implementing Updating Any Driver Integration"
metadata:
  actual:
    adr_id: 05520ea6-2077-4db4-9d74-73ff116d812b
    status: accepted
    candidate_group_id: d3adfcab-a4f0-4bac-8d43-93f5fb3e2fae
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/hooks/**
---

# Apache Drill Integration via DbApiHook and SQLAlchemy Dialect: Before Implementing Updating Any Driver Integration

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/hooks/**`

## Context

- Apache Drill provides distributed query execution across disparate schema-free and structured datastores without transactional guarantees or standard SQL row insertion mechanisms.
- The data orchestration framework standardizes database interactions under a common relational hook interface that expects standard connection management, transaction controls, and record insertion capabilities.
- To expose Apache Drill through the standardized relational hook abstraction, an adapter pattern is required to configure dialect-specific communication channels while disabling unsupported relational semantics.

## Problem Statement

Integrating Apache Drill into a unified relational database hook hierarchy presents an architectural mismatch because Drill functions as an analytical query engine without support for transactions or standard SQL record mutation. Without explicit constraints and adapter controls, downstream tasks calling generic relational hook methods encounter undefined behavior or silent failures during write and transaction management attempts.

## Decision

- **R-05520EA6-001** MUST: Before implementing or updating any driver integration, developers MUST inspect the repository dependency lock artifact to verify the exact resolved version of SQLAlchemy and related driver libraries against official API specifications.

## Policy Block

In scope:

- Data access integrations connecting workflow pipelines to Apache Drill query clusters.
- Hook implementations extending relational database interfaces for schema-agnostic query engines.

Out of scope:

- Relational database systems providing full ACID transaction semantics and standard SQL insertion capabilities.
- Non-relational data stores managed through dedicated, non-SQL client wrappers.

## Rationale

- Inheriting from DbApiHook provides consistent lifecycle management and seamless integration with existing database operator primitives across workflows.
- Explicitly raising NotImplementedError for set_autocommit and insert_rows prevents silent corruption and guarantees fail-fast semantics when incompatible relational operations are requested.
- Dynamic SQLAlchemy engine instantiation using configured dialect drivers and storage plugins isolates cluster-specific network communication protocols within connection metadata.

## Consequences

Positive:

- Establishes a uniform developer experience by exposing Apache Drill through familiar database hook interfaces.
- Fails fast with explicit explanatory errors when unsupported write or transaction operations are attempted.
- Encapsulates driver dialect and storage plugin configuration within connection parameters, decoupling query execution from cluster deployment topology.

Negative:

- Leaking unsupported interface methods from the base hook abstraction creates an imperfect interface substitution requiring caller awareness.
- Precludes generic data ingestion workflows that rely on insert_rows from utilizing this hook directly without specialized staging.

## Alternatives

- Create a distinct, non-relational base hook hierarchy specifically for analytical query engines. (rejected)
  Rejected because: Breaks interoperability with existing common SQL operators and workflow utilities that require a standard relational hook interface.
  When valid: Valid when designing an orchestration framework with dedicated analytical query abstractions independent of relational hook hierarchies.
- Implement silent no-op stubs for set_autocommit and insert_rows to satisfy the base interface. (rejected)
  Rejected because: Causes silent failures where workflows assume data was written or transactions were committed when no actual persistence occurred.
  When valid: Valid only when downstream consumers require stub compatibility and explicitly handle persistence verification out of band.

## Risks

- Workflows invoking standard relational operators may experience runtime exceptions if they invoke write or autocommit hooks.
  Mitigation: Document read-only limitations and enforce query-only execution patterns in workflow task definitions.
  Owner: Data Platform Engineering
- Incorrect dialect driver or storage plugin configuration in connection metadata causes engine initialization failures.
  Mitigation: Validate connection string structure and provide explicit error messaging prior to engine connection instantiation.
  Owner: Data Platform Engineering

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure dialect driver and storage plugin defaults within connection extra parameters to ensure consistent fallback behavior when optional fields are omitted.
- Ensure database connection URL generation validates that query parameter delimiters do not conflict with driver connection string conventions.

## Continuation Context

Verify commands:

- Discover the project test runner through the build manifest and execute test suites targeting the database hook implementations.
- Discover the static type checker configuration and execute verification across the data access provider modules.

Accept when:

- Connection acquisition instantiates the engine using configured dialect driver and storage plugin parameters and returns a raw connection.
- Calling set_autocommit raises NotImplementedError with an explanatory message confirming transactions are unsupported.
- Calling insert_rows raises NotImplementedError with an explanatory message confirming insert statements are unsupported.

## Enforcement

- Verified by: Automated unit test execution in continuous integration verifying connection instantiation and explicit exception raising.
- Verified by: Static type analysis and linting checks run during merge validation.
- Verified by: Architecture and code review validating adherence to read-only constraints on query engine hooks.
- Violation handling: Pull requests attempting to stub unsupported mutations with silent success or bypassing URL validation must be blocked until compliant.
- Violation handling: Static analysis and test failures in continuous integration block deployment.
- Exception process: Architectural exceptions must be submitted through an architecture review proposal detailing technical justification and approved by the data platform lead.
