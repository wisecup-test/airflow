---
version: 2
name: 6ccf3d7c-385f-4faa-974c-7095c0ab4b51-adoption-of-hdfs-client-library-for-webhdfs-integration-connection-resolution-instantiate-either-kerberosclient-insecureclient
description: "Adoption of hdfs Client Library for WebHDFS Integration: Connection Resolution Instantiate Either Kerberosclient Insecureclient"
metadata:
  actual:
    adr_id: 6ccf3d7c-385f-4faa-974c-7095c0ab4b51
    status: accepted
    candidate_group_id: e50edbb1-7bcb-40cc-a96d-925dc1c2103f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# Adoption of hdfs Client Library for WebHDFS Integration: Connection Resolution Instantiate Either Kerberosclient Insecureclient

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- Workflow orchestration tasks and sensors require reliable interaction with distributed Hadoop Distributed File System endpoints over HTTP/HTTPS interfaces.
- Heterogeneous cluster deployments require supporting both unauthenticated and Kerberos-secured environments alongside high-availability multi-NameNode failover setups.
- Consolidating protocol communication behind a dedicated hook and sensor abstraction ensures uniform session configuration, TLS validation, and connection error handling across tasks.

## Problem Statement

Direct or fragmented implementation of WebHDFS interactions leads to duplicated session management, inconsistent Kerberos and TLS configuration, and unreliable failover handling across multi-NameNode clusters. A standardized client adoption and encapsulation pattern is required to govern all WebHDFS operations.

## Decision

- **R-6CCF3D7C-001** MUST: Connection resolution MUST instantiate either KerberosClient or InsecureClient instances based on the declared security mode and authentication parameters of the target connection.

## Policy Block

In scope:

- All hook and sensor modules providing connectivity, status checks, and data movement with WebHDFS endpoints.
- Tasks requiring Kerberos-authenticated or insecure HTTP/HTTPS communication with HDFS clusters.

Out of scope:

- Filesystem integrations using native IPC/RPC protocols or local filesystem interfaces.
- Third-party cloud object store connectors utilizing distinct storage provider protocols.

## Rationale

- The hdfs client library provides production-tested bindings for WebHDFS REST operations, including integrated Kerberos security support and session customizability.
- Encapsulating client instantiation within a centralized hook enables seamless failover across multiple NameNodes via upfront socket probing before initiating operations.
- Standardized hook interfaces simplify sensor and task implementations by abstracting connection resolution, status queries, and stream uploads behind consistent contracts.

## Consequences

Positive:

- Standardizes WebHDFS connection setup, session management, and credential resolution across tasks and sensors.
- Provides resilient multi-NameNode probing and failover prior to dispatching operational filesystem requests.
- Encapsulates protocol details such as path verification, file upload streaming, and status checking behind high-level hook methods.

Negative:

- Binds WebHDFS operations to the lifecycle, interface stability, and maintenance cadence of the third-party hdfs client library.
- Adds configuration complexity to support disparate authentication modes, custom TLS certificates, and NameNode discovery semantics.
- Dual client paths for insecure and Kerberos-authenticated clusters require separate regression validation and credential testing.

## Alternatives

- Direct HTTP execution via generic HTTP client libraries (rejected)
  Rejected because: Requires reimplementing WebHDFS-specific protocol serialization, Kerberos delegation tokens, multi-NameNode failover logic, and streaming semantics.
  When valid: Environments with strict zero-dependency requirements or where only a single static endpoint needs an unauthenticated ping.
- Direct execution of command-line filesystem binaries via subprocess (rejected)
  Rejected because: Introduces heavy external process invocation overhead, complex standard output parsing, and host-level binary runtime dependencies.
  When valid: Legacy bare-metal systems where command-line distribution utilities are pre-installed and Python client bindings are prohibited.

## Risks

- Upstream hdfs library API changes or deprecations could disrupt client connections and authentication flows.
  Mitigation: Isolate client instantiation behind hook methods with explicit fallback and error mapping to internal exception types.
  Owner: engineering team
- Socket probing against unreachable NameNodes could cause task timeouts or latency spikes in degraded network environments.
  Mitigation: Implement strict socket timeouts and configurable retry policies during NameNode discovery in the hook.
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
- Ensure socket probing timeouts during NameNode reachability checks are bounded to prevent task stalls during high-availability failover.
- Pass connection-level security configurations including TLS flags, custom CA bundles, and client certificates directly to underlying session objects.
- Sensors should invoke path validation methods on the hook rather than retaining long-lived connection handles across execution cycles.

## Continuation Context

Verify commands:

- Run the project test runner targeting provider modules to verify hook and sensor WebHDFS behavior against mock endpoints.
- Execute repository lint and architectural rule checks to ensure external WebHDFS client libraries are only imported within approved hook boundaries.

Accept when:

- All components interacting with WebHDFS resolve connections through designated hook abstractions utilizing the hdfs client library.
- Automated test suites pass without unmanaged HTTP client calls or direct un-encapsulated socket connections in task execution paths.
- Security authentication modes correctly instantiate KerberosClient or InsecureClient instances matching the active environment configuration.

## Enforcement

- Verified by: Automated static analysis checks enforcing hook usage and prohibiting direct external client instantiations outside provider modules.
- Verified by: Integration test suites verifying connection probing, authentication mode branching, and file status retrieval against mock endpoints.
- Verified by: Peer review on all contributions touching WebHDFS sensors or hooks.
- Violation handling: Code reviews block merge requests containing ad-hoc HTTP calls or un-encapsulated filesystem client invocations for WebHDFS.
- Violation handling: Static analysis flags direct third-party client imports outside approved hook boundaries.
- Violation handling: Flagged implementations must refactor logic into the standardized WebHDFSHook abstraction.
- Exception process: Submit an architectural review request detailing the cluster constraints that necessitate non-standard WebHDFS access.
- Exception process: Obtain approval from integration maintainers before introducing any alternate transport or client dependency.
- Exception process: Document deviations within workflow definitions alongside planned migration paths to standard hook abstractions.
