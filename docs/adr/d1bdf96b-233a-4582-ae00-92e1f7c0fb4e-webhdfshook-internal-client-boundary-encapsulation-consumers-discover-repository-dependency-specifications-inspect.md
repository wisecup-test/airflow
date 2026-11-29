---
version: 2
name: d1bdf96b-233a-4582-ae00-92e1f7c0fb4e-webhdfshook-internal-client-boundary-encapsulation-consumers-discover-repository-dependency-specifications-inspect
description: "WebHDFSHook Internal Client Boundary Encapsulation: Consumers Discover Repository Dependency Specifications Inspect"
metadata:
  actual:
    adr_id: d1bdf96b-233a-4582-ae00-92e1f7c0fb4e
    status: accepted
    candidate_group_id: f420195f-d8cd-4cc7-9039-6f280a91da1f
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# WebHDFSHook Internal Client Boundary Encapsulation: Consumers Discover Repository Dependency Specifications Inspect

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- Task execution and log persistence components require reliable interaction with external distributed file systems without embedding transport-level connection management.
- External storage services exhibit variable deployment topologies, including multi-namenode failover configurations, distinct authentication schemes, and transport encryption requirements.
- Direct instantiation of low-level HTTP client sessions or third-party client drivers within consumers creates coupling to transport protocols and duplicates credential resolution logic.
- An internal API boundary pattern isolates transport mechanics and authentication behind cohesive hook interfaces that expose high-level storage primitives.

## Problem Statement

Coupling consumer components directly to third-party distributed storage client libraries and transport configurations causes duplicated authentication handling, inconsistent failover management across cluster endpoints, and difficult testing. A dedicated internal client interface is required to encapsulate connection resolution and storage primitives behind a standardized contract.

## Decision

- **R-D1BDF96B-001** MUST: Consumers MUST discover repository dependency specifications, inspect resolved lock artifacts for external client libraries, and verify version-specific interface contracts before implementing storage integration points.

## Policy Block

In scope:

- Internal logging, task execution, and data movement components requiring interaction with WebHDFS endpoints.

Out of scope:

- In-memory mock implementations and localized ephemeral storage operations not targeting distributed remote clusters.

## Rationale

- Encapsulating remote interactions within an internal client boundary centralizes failover logic and credential parsing, preventing divergent implementations across handlers.
- Exposing domain-oriented methods simplifies consumer code, allowing log I/O components to focus on data lifecycle without managing HTTP socket lifecycles or transport authentication protocols.
- Decoupling consumers from direct third-party client dependencies facilitates unit testing through interface isolation.

## Consequences

Positive:

- Centralized endpoint resolution and multi-node connection probing ensure consistent fault tolerance across all callers.
- Security configuration, transport security options, and authentication mechanisms are maintained in a unified location.
- Consumers remain decoupled from external library APIs and network session lifecycles.

Negative:

- Introducing an abstraction layer requires maintaining internal wrapper methods that mirror underlying client capabilities.
- Advanced library-specific streaming or configuration options must be explicitly plumbed through the internal hook contract.

## Alternatives

- Direct Client Invocation in Consumer Handlers (rejected)
  Rejected because: Duplicating network socket checks, authentication negotiation, and HTTP session lifecycles within each consumer creates inconsistent behavior and high maintenance overhead.
  When valid: Prototyping isolated scripts where connection reuse and standardized authentication are unnecessary.
- Generic File System Abstraction Interface (deferred)
  Rejected because: A generalized multi-backend abstraction adds unnecessary complexity when specific WebHDFS semantics and failover mechanics are required.
  When valid: When a unified abstraction layer across completely heterogeneous remote storage technologies is required.

## Risks

- Hook method surface may drift from underlying client library capabilities if upstream library releases new features.
  Mitigation: Expose configurable keyword arguments in storage contracts to forward operational parameters to the underlying client.
  Owner: engineering team
- Silent connection failover failures if all configured endpoints are unreachable.
  Mitigation: Ensure explicit hook-specific exceptions are raised when endpoint probing fails across all candidate addresses.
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
- Consumers should leverage cached property accessors to lazily instantiate hook connections using connection identifiers obtained from configuration.
- Storage hooks should support socket availability probes across comma-delimited endpoint lists before initiating full client session handshakes.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis and linting suites to ensure no direct client imports exist outside the hook module.
- Discover and execute unit and integration test suites validating hook connection discovery and consumer I/O delegation.

Accept when:

- All consumer storage operations delegate directly to hook methods without instantiating external network sessions.
- Integration tests confirm failover and authentication negotiation succeed across configured endpoints.
- Static verification and test suites pass without violations.

## Enforcement

- Verified by: Automated static analysis checks flagging unauthorized external client imports in consumer modules.
- Verified by: Peer code review during integration pipeline execution.
- Violation handling: Pull requests bypassing the hook boundary will fail code review and automated quality gate checks.
- Exception process: Exceptions require documented architectural approval and formal tracking in the project issue repository.
