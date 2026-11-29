---
version: 2
name: 9047c591-d3d9-4b21-86f4-9231bada0310-hive-cli-and-beeline-execution-abstraction-via-paired-operator-and-hook-architecture-before-implementing-modifying-components-that-interface
description: "Hive CLI and Beeline Execution Abstraction via Paired Operator and Hook Architecture: Before Implementing Modifying Components That Interface"
metadata:
  actual:
    adr_id: 9047c591-d3d9-4b21-86f4-9231bada0310
    status: accepted
    candidate_group_id: f1a79f03-c471-42cf-a288-95fe709017fe
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Hive CLI and Beeline Execution Abstraction via Paired Operator and Hook Architecture: Before Implementing Modifying Components That Interface

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Orchestrating Apache Hive workloads requires constructing complex command-line arguments, handling JDBC connection strings, formatting runtime configuration parameters, and managing external subprocess lifecycles.
- Directly embedding process invocation and connection resolution logic inside workflow task operators creates tight coupling and inhibits code reuse across distinct Hive operations.
- The codebase establishes a distinct separation of concerns by pairing HiveOperator with HiveCliHook to isolate command-line execution and credential assembly from task scheduling.

## Problem Statement

Executing Hive queries directly within orchestration workflows requires constructing CLI arguments, validating connection parameters, managing Kerberos and JDBC URLs, handling temporary script files, injecting runtime configurations, and managing subprocess lifecycles. Without a standardized operator-and-hook abstraction, query execution logic becomes duplicated, error-prone, insecure, and tightly coupled to process execution mechanics.

## Decision

- **R-9047C591-001** MUST: Before implementing or modifying components that interface with external Hive provider dependencies, developers MUST inspect the repository dependency manifests and authoritative resolution lock artifacts to verify and bind against the exact resolved dependency versions.

## Policy Block

In scope:

- Workflow operators and hooks orchestrating Apache Hive query execution or data loading.
- Integrations interacting with Hive CLI or Beeline external command-line interfaces.

Out of scope:

- Direct database connections managed via pure Python DBAPI or SQLAlchemy drivers not utilizing CLI binaries.
- Non-Hive database integrations within the workflow orchestration ecosystem.

## Rationale

- Encapsulating CLI argument construction and authentication assembly in HiveCliHook allows multiple operators to reuse connection management logic consistently.
- Separating query preparation and Jinja template translation in HiveOperator ensures queries are sanitized and formatted prior to execution.
- Providing standardized subprocess lifecycle hooks enables clean job termination and query dry-run validation without modifying orchestration core logic.

## Consequences

Positive:

- Decouples workflow task orchestration from low-level subprocess execution and CLI parameter serialization.
- Centralizes connection configuration, Kerberos authentication assembly, and Beeline parameter validation within a dedicated hook abstraction.
- Provides consistent query pre-processing, templating translation, and pre-execution dry-run syntax verification.

Negative:

- Requires the underlying host environment to possess installed and properly configured Hive CLI or Beeline client binaries.
- Subprocess lifecycle tracking introduces operational complexity regarding signal handling, timeout enforcement, and zombie process prevention.

## Alternatives

- Direct subprocess execution within HiveOperator without an intermediary Hook abstraction (rejected)
  Rejected because: Couples workflow task scheduling directly to operating system process management, eliminates hook reusability across other operators, and hinders test isolation.
  When valid: Only valid in trivial single-purpose scripts where connection pooling and configuration management are unnecessary.
- Native Python JDBC or DBAPI client drivers without external CLI wrappers (deferred)
  Rejected because: Certain enterprise cluster environments mandate native Beeline Kerberos credential configurations and legacy MapReduce queue parameters that CLI wrappers natively provide.
  When valid: Valid when pure Python DBAPI drivers fully support all required authentication and session configuration protocols across target clusters.

## Risks

- Missing or incompatible CLI binaries in the worker environment can lead to runtime execution failures.
  Mitigation: Validate the presence and version of local client binaries during initialization and surface actionable diagnostic errors upon invocation failure.
  Owner: engineering team
- Long-running subprocesses may become orphaned during task cancellations or worker restarts.
  Mitigation: Implement explicit kill handlers that terminate spawned subprocess groups and clean up allocated temporary resources upon receiving cancellation signals.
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
- Instantiate HiveCliHook via lazy or cached property access within HiveOperator to defer external connection lookups until execution time.
- Ensure temporary files used for query buffering are properly cleaned up using standard context manager patterns regardless of execution success or failure.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis and linting test suites to verify operator and hook type compliance.
- Discover and execute the provider integration and unit test suites covering Hive operator and hook workflows.

Accept when:

- All discovered unit and integration tests for HiveOperator and HiveCliHook pass without errors.
- Static verification confirms all CLI command constructions enforce schema sanitization and subprocess resource cleanup.

## Enforcement

- Verified by: Automated test suites validating operator execution, parameter rendering, and hook subprocess invocation.
- Verified by: Peer code review verifying adherence to the operator-hook separation pattern for data processing integrations.
- Violation handling: Pull requests introducing direct subprocess execution or unvalidated CLI parameter construction within operators will be blocked.
- Violation handling: Violations discovered in existing workflows must be refactored to route execution through the appropriate hook abstraction.
- Exception process: Submit an architectural exception request detailing why the standard paired operator and hook abstraction cannot satisfy specific cluster connection requirements.
- Exception process: Exceptions must receive approval from the data platform engineering lead and document compensating security controls.
