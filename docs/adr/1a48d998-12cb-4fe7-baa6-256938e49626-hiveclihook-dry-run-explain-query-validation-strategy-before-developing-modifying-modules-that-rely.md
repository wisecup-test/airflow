---
version: 2
name: 1a48d998-12cb-4fe7-baa6-256938e49626-hiveclihook-dry-run-explain-query-validation-strategy-before-developing-modifying-modules-that-rely
description: "HiveCliHook Dry-Run EXPLAIN Query Validation Strategy: Before Developing Modifying Modules That Rely"
metadata:
  actual:
    adr_id: 1a48d998-12cb-4fe7-baa6-256938e49626
    status: accepted
    candidate_group_id: c01ee836-1177-4438-8384-ead6f52761a5
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/hooks/**
---

# HiveCliHook Dry-Run EXPLAIN Query Validation Strategy: Before Developing Modifying Modules That Rely

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/hooks/**`

## Context

- A client hook provides an embedded test_hql method designed to validate query statements prior to submitting full batch execution workloads.
- The method deconstructs multi-statement queries, isolates table creation and insert queries, and prefixes statements with an explain clause to test query validity via the client CLI.
- Static analysis identified this dry-run testing mechanism under unit testing facets, despite the implementation existing within an operational integration hook across only a single file.

## Problem Statement

Operational integration hooks that embed ad-hoc query validation routines blur the boundary between client runtime execution and test infrastructure, creating confusion around automated testing strategies and complicating unit test isolation.

## Decision

- **R-1A48D998-001** MUST: Before developing or modifying modules that rely on versioned third-party interfaces, developers MUST inspect the authoritative project dependency lock artifact to determine the exact pinned version and confirm API compatibility against official documentation.

## Policy Block

In scope:

- Database and query engine client hooks that implement pre-flight query validation or dry-run execution routines.

Out of scope:

- Dedicated test suites, standalone integration test suites, and general data transformation operators.

Exceptions:

- **EXC-39-001** Client CLI environments lack plan explanation capabilities or mock endpoints for query compilation checks.
  Approval: Architecture Review Committee
  Documentation: Document the lack of dry-run capabilities in the service hook specification.

## Rationale

- Executing an explain clause identifies syntax and compilation issues without allocating distributed cluster compute resources.
- Single-file heuristic evidence indicates this is an isolated implementation pattern rather than a repository-wide testing architecture standard.
- Separating validation helpers from production hook abstractions prevents coupling client connection management to synthetic test harnesses.

## Consequences

Positive:

- Prevents expensive failed cluster tasks by catching query syntax errors during dry-run validation.
- Standardizes query pre-flight testing mechanisms across data processing workflows.

Negative:

- Subprocess-based query explanation introduces additional network round-trips and connection setup overhead.
- Couples query syntax verification to live engine connectivity rather than pure static analysis.

## Alternatives

- Pure static AST query parsing without engine connectivity (rejected)
  Rejected because: Client-side static analysis cannot validate catalog metadata, column existence, or partition validity against live schemas.
  When valid: When network connectivity to the target query engine is unavailable in the execution environment.
- Full speculative query execution against staging tables (rejected)
  Rejected because: Full execution incurs heavy resource consumption, latency, and unnecessary storage churn.
  When valid: When complete integration verification including runtime performance benchmarks is mandated.

## Risks

- Dry-run validation queries may succeed even if underlying runtime data constraints or dynamic partitions fail during execution.
  Mitigation: Treat explain-based validation strictly as static plan verification and accompany it with runtime data quality checks.
  Owner: Data Platform Team
- Embedding validation methods in operational hooks encourages mixing test harnesses with production business logic.
  Mitigation: Enforce architectural boundaries via linter rules separating test modules from client hooks.
  Owner: Quality Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the project test suite runner configuration to ensure automated test suites remain strictly decoupled from hook runtime modules.
- Ensure pre-flight validation methods parse multi-statement scripts cleanly without side effects on production catalogs.

## Continuation Context

Verify commands:

- find . -type f -exec grep -l 'test_hql' {} + | wc -l
- git diff --name-only HEAD~1 | xargs -r grep -n 'def test_' || true

Accept when:

- Pre-flight query validation methods execute explain queries without generating persistent state changes in the catalog.
- Runtime hook implementations do not substitute for formal automated test suites in dedicated test directories.

## Enforcement

- Verified by: Static analysis and automated pull request code reviews
- Verified by: Architectural module boundary linters in continuous integration pipelines
- Violation handling: Flag pull requests introducing test harnesses inside operational client hooks for architectural redesign.
- Violation handling: Reject code changes that introduce unvalidated query execution in pre-flight routines.
- Exception process: Submit an architecture exception request detailing why engine-level dry-run capabilities cannot be decoupled from the client hook.
- Exception process: Obtain approval from the Data Platform and Quality Engineering leads.
