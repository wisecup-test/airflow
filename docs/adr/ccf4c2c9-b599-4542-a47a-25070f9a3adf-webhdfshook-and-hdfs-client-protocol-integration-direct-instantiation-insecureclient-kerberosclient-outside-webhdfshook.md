---
version: 2
name: ccf4c2c9-b599-4542-a47a-25070f9a3adf-webhdfshook-and-hdfs-client-protocol-integration-direct-instantiation-insecureclient-kerberosclient-outside-webhdfshook
description: "WebHDFSHook and hdfs Client Protocol Integration: Direct Instantiation Insecureclient Kerberosclient Outside Webhdfshook"
metadata:
  actual:
    adr_id: ccf4c2c9-b599-4542-a47a-25070f9a3adf
    status: accepted
    candidate_group_id: 8b18008a-1294-4948-bfef-7126718b8d41
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/**
---

# WebHDFSHook and hdfs Client Protocol Integration: Direct Instantiation Insecureclient Kerberosclient Outside Webhdfshook

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/**`

## Context

- External interactions with distributed filesystem clusters require standard network protocol endpoints rather than direct low-level RPC connections.
- Interacting with WebHDFS REST endpoints necessitates robust connection management, including multi-namenode failover detection, active server probing, and support for authentication mechanisms such as Kerberos and mutual TLS.
- Sensor operators and remote logging subsystems require a unified contract for checking path existence, uploading files, and streaming remote log contents without duplicating HTTP session and authentication logic.

## Problem Statement

Directly exposing HTTP REST communication or raw client initialization across sensors, loggers, and operators creates fractured authentication workflows, duplicates socket-level failover handling across redundant namenodes, and risks protocol drift across distributed filesystem interactions.

## Decision

- **R-CCF4C2C9-001** MUST_NOT: Direct instantiation of InsecureClient or KerberosClient outside of WebHDFSHook MUST NOT be permitted; all sensor operators, remote log handlers, and asset integrations MUST access filesystem clients through the hook interface.

## Policy Block

In scope:

- Remote file operations, path existence checks, file transfers, and remote log persistence interacting with HDFS clusters over WebHDFS REST endpoints.
- Provider hooks, sensors, and remote log handlers interfacing with distributed filesystem storage.

Out of scope:

- Native filesystem RPC protocols, local filesystem operations, or cloud object storage integrations that do not utilize WebHDFS endpoints.

## Rationale

- Centralizing WebHDFS REST client lifecycle and authentication in WebHDFSHook prevents code duplication and enforces uniform security policies across sensors and log handlers.
- Active socket probing across configured namenodes ensures reliable failover resolution in high-availability cluster deployments before attempting HTTP REST transactions.
- Abstracting the underlying hdfs client library behind standardized hook methods isolates upstream protocol modifications and simplifies testing via interface mocking.

## Consequences

Positive:

- Standardized authentication and transport security handling across all external filesystem interactions.
- Resilient multi-namenode failover detection via pre-flight network socket reachability checks.
- Clean separation of concerns between protocol transport mechanics and operator execution logic.

Negative:

- Sequential socket connectivity probing during client initialization introduces network latency when multiple inactive namenodes precede an active node.
- Dependency on external REST client library constraints requires continuous alignment with upstream protocol capabilities.

## Alternatives

- Direct HTTP client implementation using generic HTTP request sessions without the hdfs client library (rejected)
  Rejected because: Reimplementing WebHDFS REST specifications, status payload deserialization, and multi-part upload streaming increases maintenance overhead and defect surface.
  When valid: Lightweight environments where introducing external library dependencies is strictly forbidden.
- Native Hadoop filesystem IPC protocol client bindings (rejected)
  Rejected because: Native IPC protocols require heavy binary dependencies and JVM bindings that complicate lightweight deployment environments.
  When valid: High-throughput workloads where HTTP REST transport overhead becomes a measurable bottleneck.

## Risks

- Socket reachability probing may hang or delay execution if network timeouts are unconstrained during namenode failover.
  Mitigation: Enforce explicit connection timeouts on socket probes and fail fast to alternative configured hosts.
  Owner: Engineering Team
- Misconfiguration of security parameters or SSL certificate paths may cause authentication failures at task runtime.
  Mitigation: Provide clear validation exceptions such as AirflowWebHDFSHookException and validate credentials during connection retrieval.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Concrete hook implementations must ensure socket descriptors are explicitly closed immediately after connection probing to prevent resource leaks.
- Client session instances should be reused across repeated operations within a task lifecycle where appropriate to optimize connection pooling.

## Continuation Context

Verify commands:

- Discover the project test runner and execute unit tests targeting the hook and sensor modules to verify connection establishment and error handling.
- Discover and run the project static analysis and linting suite across provider modules to confirm compliance with typing and contract conventions.

Accept when:

- All unit and integration test suites validating remote filesystem hook operations and sensor poking logic execute with zero failures.
- Static type checkers and code linters report no violations against hook abstractions and protocol client interfaces.

## Enforcement

- Verified by: Automated continuous integration pipelines validating unit test execution against mocked WebHDFS endpoints.
- Verified by: Static analysis and architectural lint checks verifying that all external filesystem calls route through authorized hook interfaces.
- Verified by: Peer review during code integration.
- Violation handling: Continuous integration failure for direct client instantiations or bypassed hook methods.
- Violation handling: Mandatory refactoring of unencapsulated protocol calls prior to code review approval.
- Exception process: Submission of an architectural review request detailing technical constraints preventing hook adoption.
- Exception process: Formal approval documented by the platform engineering lead.
