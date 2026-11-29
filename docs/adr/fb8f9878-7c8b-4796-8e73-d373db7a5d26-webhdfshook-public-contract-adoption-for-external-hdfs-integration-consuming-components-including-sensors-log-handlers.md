---
version: 2
name: fb8f9878-7c8b-4796-8e73-d373db7a5d26-webhdfshook-public-contract-adoption-for-external-hdfs-integration-consuming-components-including-sensors-log-handlers
description: "WebHDFSHook Public Contract Adoption for External HDFS Integration: Consuming Components Including Sensors Log Handlers"
metadata:
  actual:
    adr_id: fb8f9878-7c8b-4796-8e73-d373db7a5d26
    status: accepted
    candidate_group_id: 54281409-5f32-4fe0-8506-d929aeed92d8
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Public Contract Adoption for External HDFS Integration: Consuming Components Including Sensors Log Handlers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- External interaction with distributed file systems requires managing security modes, connection pooling, and multi-host failover.
- Sensors, remote task log handlers, and asset resolvers within the provider package need reliable and consistent access to remote filesystem endpoints.
- Direct client instantiation across distinct components leads to fragmented transport configurations, scattered Kerberos handling, and divergent retry logic.

## Problem Statement

Directly instantiating external HTTP client libraries across multiple distributed tasks, sensors, and logging handlers creates inconsistent authentication management, uncoordinated namenode failover, and leaking of low-level transport concerns into operational components.

## Decision

- **R-FB8F9878-001** MUST: Consuming components including sensors, log handlers, and asset resolvers MUST invoke standardized hook contract methods such as check_for_path, load_file, read_file, or get_conn rather than establishing raw HTTP sessions.

## Policy Block

In scope:

- All operators, sensors, log handlers, and asset resolvers interacting with remote HDFS clusters via WebHDFS REST endpoints.
- Connection lifecycle management, host health discovery, and client authentication within the distributed filesystem provider.

Out of scope:

- Local filesystem interactions that do not require network transport or distributed storage coordination.
- Alternative storage backends governed by separate dedicated hook abstractions.

## Rationale

- Encapsulating external client management behind WebHDFSHook ensures consistent application of authentication modes including Kerberos and insecure proxy delegation.
- Active socket validation against comma-separated namenode configurations provides robust failover handling before client initialization.
- Standardized contract methods check_for_path, load_file, and read_file ensure unified operational behaviors and exception handling across diverse calling contexts.

## Consequences

Positive:

- Centralizes authentication, mutual TLS configuration, and session management within a single public hook contract.
- Provides automated high-availability failover across multiple namenodes via active socket checks prior to client construction.
- Shields upstream consumers such as sensors and task log handlers from raw HTTP client internals and protocol changes.
- Normalizes external transport failures into domain-specific exception types for predictable error propagation.

Negative:

- Indirection introduced by wrapping underlying client libraries requires maintaining adapter parity when upstream capabilities evolve.
- Sequential socket probing across comma-separated namenode addresses can introduce latency during connection initialization if initial endpoints are unresponsive.

## Alternatives

- Direct third-party client library instantiation across individual sensors and log handlers (rejected)
  Rejected because: Causes widespread duplication of authentication logic, certificate handling, and namenode failover code, creating maintenance fragility and inconsistent configuration.
  When valid: Valid only in isolated one-off scripts where connection reusability and centralized credential management are not required.
- Execution of external command-line HDFS binaries via subshell execution (rejected)
  Rejected because: Introduces host binary dependencies, process execution overhead, brittle string parsing, and complex security delegation challenges in containerized worker environments.
  When valid: Valid only when running on cluster nodes with pre-installed binary distributions and Kerberos ticket cache configurations without HTTP REST availability.
- Encapsulated WebHDFSHook adapter exposing uniform public contracts for remote operations (accepted)
  Rejected because: None
  When valid: Standard architectural approach across provider components requiring secure, failover-tolerant interaction with distributed filesystem HTTP interfaces.

## Risks

- Sequential socket polling across unresponsive namenodes may introduce startup latency under high cluster degradation.
  Mitigation: Implement bounded timeouts on connection checks and cache active namenode selections for subsequent task invocations.
  Owner: engineering team
- Underlying client library protocol updates could break internal session or authentication parameter extraction.
  Mitigation: Maintain automated contract verification suites and enforce strict lockfile version grounding prior to upgrading external client dependencies.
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
- Instantiate WebHDFSHook using designated connection identifiers to preserve separation between configuration storage and execution logic.
- Ensure all optional connection properties such as mutual TLS certificates, SSL verification flags, custom headers, and cookies are supplied via connection metadata.

## Continuation Context

Verify commands:

- Discover and execute the repository unit and contract test suite targeting public hook methods, namenode failover, and authentication client resolution.
- Discover and run repository static analysis and type checking to confirm that all external filesystem interactions route through WebHDFSHook.
- Discover and execute integration verification to test end-to-end sensor poke and remote log IO operations against mock or live WebHDFS endpoints.

Accept when:

- All unit and integration contract tests for hook client operations and namenode failover pass without errors.
- All consuming sensors and log handlers successfully communicate with external endpoints through the standardized hook contracts.
- Static analysis confirms no direct client imports or unhandled transport exceptions outside the designated hook boundary.

## Enforcement

- Verified by: Automated contract and unit test suites verifying hook client instantiation, namenode discovery, and operation dispatch.
- Verified by: Static analysis checks ensuring no external client libraries are instantiated directly inside sensor or logging modules.
- Verified by: Mandatory code review verifying compliance with the public hook interface boundary.
- Violation handling: Pull requests introducing direct external client calls or bypassing hook encapsulation will be blocked during automated review.
- Violation handling: Discovered violations must be refactored to delegate remote filesystem operations to the standardized hook methods.
- Exception process: Exceptions require submission of an architectural rationale documenting why the standardized hook contract cannot satisfy operational requirements.
- Exception process: Approval must be granted by integration maintainers prior to merging any custom external transport logic.
