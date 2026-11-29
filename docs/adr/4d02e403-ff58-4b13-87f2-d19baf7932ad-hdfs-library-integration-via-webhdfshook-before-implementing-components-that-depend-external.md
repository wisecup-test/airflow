---
version: 2
name: 4d02e403-ff58-4b13-87f2-d19baf7932ad-hdfs-library-integration-via-webhdfshook-before-implementing-components-that-depend-external
description: "hdfs Library Integration via WebHDFSHook: Before Implementing Components That Depend External"
metadata:
  actual:
    adr_id: 4d02e403-ff58-4b13-87f2-d19baf7932ad
    status: accepted
    candidate_group_id: 10ee66a9-29b8-4731-8951-fb3adbd8e6f1
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# hdfs Library Integration via WebHDFSHook: Before Implementing Components That Depend External

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- The provider package requires reliable interaction with Apache HDFS clusters using the WebHDFS REST interface.
- Distributed HDFS deployments often configure redundant NameNode hosts for high availability, requiring connection probing before issuing requests.
- Cluster authentication varies between unauthenticated proxy-user access and Kerberos-authenticated sessions with optional mTLS security.

## Problem Statement

Direct interaction with distributed HDFS clusters exposes sensor operators and dataset components to network topology differences, multi-host failover requirements, and varying authentication protocols. Without a centralized hook adapter, downstream components would duplicate socket probing, session management, and authentication branching, leading to inconsistent error recovery and fragile connection handling.

## Decision

- **R-4D02E403-001** MUST: Before implementing components that depend on external client libraries, developers MUST inspect the repository lock artifact to determine the exact resolved dependency version and confirm API compatibility against official documentation.

## Policy Block

In scope:

- Components within the HDFS provider interacting with the WebHDFS REST interface
- Sensors and operators verifying file and directory presence on HDFS clusters

Out of scope:

- Components interacting with non-HDFS file systems or object storage endpoints
- Interactions using native protocol binaries that bypass the WebHDFS HTTP gateway

## Rationale

- Encapsulating the hdfs library inside WebHDFSHook provides a single location for managing active NameNode discovery and failover via TCP socket probing.
- Centralizing session configuration ensures SSL, mTLS, custom headers, and Kerberos authentication are handled uniformly across all HDFS operations.
- Sensors can focus on polling logic by querying clean hook interfaces such as check_for_path and get_conn rather than managing client lifecycle details.

## Consequences

Positive:

- Centralizes NameNode failover probing and client lifecycle management in a single hook abstraction.
- Standardizes security negotiation across KerberosClient and InsecureClient access patterns.
- Decouples sensor operators and asset URI handlers from direct low-level transport session construction.

Negative:

- Sequential socket probing across unresponsive NameNode hosts introduces connection latency before falling back or raising errors.
- Requires connection configuration to adhere strictly to a standardized extra schema for TLS certificates and session parameters.

## Alternatives

- Direct hdfs client instantiation within sensor poke methods (rejected)
  Rejected because: Duplicating socket failover probing, session configuration, and authentication handling across individual sensors degrades maintainability and increases configuration drift.
  When valid: Standalone scripts operating outside the provider framework where connection reuse and multi-host failover are unnecessary.
- Subprocess execution of native command-line client binaries (rejected)
  Rejected because: Requires external binary distribution on all worker nodes and bypasses programmatic session and security configuration within the runtime.
  When valid: Legacy cluster environments where the WebHDFS HTTP REST interface is disabled.

## Risks

- Sequential TCP socket probing across unresponsive NameNode hosts can introduce operational latency during client initialization.
  Mitigation: Configure sensible socket connection timeouts and order the primary active NameNode first in host lists.
  Owner: engineering team
- Incompatible or missing security dependencies can cause runtime failures when Kerberos authentication is enabled.
  Mitigation: Validate Kerberos environment dependencies during initialization and emit actionable error messages when security extensions fail to load.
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
- Configure multiple NameNode hosts as comma-separated values in connection definitions to enable automated failover socket probing.
- Attach mTLS certificates, private keys, custom headers, and cookies through connection extra properties for secure session negotiation.

## Continuation Context

Verify commands:

- Discover and execute the test runner configured in the repository to validate hook connection failover and sensor polling logic.
- Discover and execute project static type checking and linting tools to verify interface conformity across provider modules.

Accept when:

- All automated test cases for WebHDFSHook and related sensors pass successfully without transport or authentication failures.
- Static type analysis confirms correct typing signatures across all hook and sensor interface boundaries.

## Enforcement

- Verified by: Automated unit and integration test suites validating hook connection failover and sensor polling.
- Verified by: Static analysis and linting checks enforcing hook encapsulation boundaries.
- Verified by: Peer code reviews verifying provider interface compliance.
- Violation handling: Pull requests that instantiate client libraries directly without WebHDFSHook abstraction are blocked during code review.
- Violation handling: Static analysis failures prevent merging into main release branches.
- Exception process: Architectural exception requests must be submitted through an architectural review proposal and approved by maintainers.
