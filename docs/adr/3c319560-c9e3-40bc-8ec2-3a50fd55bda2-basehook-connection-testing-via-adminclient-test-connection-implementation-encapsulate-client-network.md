---
version: 2
name: 3c319560-c9e3-40bc-8ec2-3a50fd55bda2-basehook-connection-testing-via-adminclient-test-connection-implementation-encapsulate-client-network
description: "BaseHook Connection Testing via AdminClient: Test Connection Implementation Encapsulate Client Network"
metadata:
  actual:
    adr_id: 3c319560-c9e3-40bc-8ec2-3a50fd55bda2
    status: accepted
    candidate_group_id: 3be89000-2cd5-4141-b4e5-77d51c46b04c
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/hooks/**
---

# BaseHook Connection Testing via AdminClient: Test Connection Implementation Encapsulate Client Network

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/hooks/**`

## Context

- External service integrations require verification of connection parameters and cluster accessibility prior to executing orchestration workflows.
- BaseHook provides a standard test_connection interface returning a boolean status and message tuple for connection health inspection.
- The hook delegates cluster discovery to AdminClient list_topics within bounded execution limits to confirm operational connectivity.

## Problem Statement

External orchestration tasks fail during runtime if target broker configurations, credentials, or network routes are invalid, necessitating an isolated probe mechanism within the connection hook to test connectivity without executing workflow payloads.

## Decision

- **R-3C319560-001** MUST: The test_connection implementation MUST encapsulate client network interactions through AdminClient list_topics within structured exception handling to return diagnostic messages rather than bubbling unhandled exceptions.

## Policy Block

In scope:

- Hook classes extending BaseHook that manage communication with external broker clusters.
- Components implementing test_connection for runtime connectivity validation.

Out of scope:

- Core orchestration engine scheduling and execution pipelines.
- Operators and sensors that execute workflow workloads after connection establishment.

## Rationale

- Implementing test_connection enables interactive verification of connection parameters and authentication credentials without running pipeline tasks.
- Using AdminClient metadata requests bounded by timeouts ensures lightweight connectivity confirmation without mutating cluster state or generating message traffic.
- Structured exception interception standardizes error reporting across diverse network failure modes and invalid client configurations.

## Consequences

Positive:

- Standardizes connectivity verification across hook implementations via a consistent status and message interface.
- Enables proactive detection of misconfigured broker addresses, missing authentication credentials, or network partition issues.
- Prevents workflow task execution against unreachable or misconfigured external clusters.

Negative:

- Requires maintaining dedicated client probe logic alongside standard connection initialization.
- Imposes runtime network latency during connection verification probes.

## Alternatives

- Rely exclusively on pipeline task runtime failures for connection troubleshooting (rejected)
  Rejected because: Postponing connectivity discovery to task execution increases execution failure noise and complicates operational debugging.
  When valid: Environments where network probes are prohibited by strict security policies.
- Execute full producer or consumer message publishing cycles for verification (rejected)
  Rejected because: Publishing and consuming operational test messages pollutes topic streams and introduces unnecessary side effects.
  When valid: End-to-end integration environments requiring synthetic transaction validation.

## Risks

- Probe requests may hang if underlying client timeout handling is omitted or improperly configured.
  Mitigation: Enforce explicit timeout parameters on all client metadata calls within test_connection.
  Owner: Engineering Team
- Intermittent network blips during test_connection execution can yield false-negative health indications.
  Mitigation: Return clear diagnostic strings detailing the underlying exception to aid operators in distinguishing transient failures from configuration errors.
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
- Derive connection parameters dynamically from the configured connection configuration dictionary before instantiating client admin instances.
- Ensure optional cloud authentication hooks are resolved gracefully through compatibility mechanisms when interacting with managed provider environments.

## Continuation Context

Verify commands:

- Discover and run the project test execution runner targeting hook connection testing modules.
- Discover and run the project code linter and type checker to verify test_connection signature compliance.

Accept when:

- The test_connection method returns a valid boolean and message tuple across successful probe and exception scenarios.
- All discovery-based static analysis and test runner suites exit cleanly without errors.

## Enforcement

- Verified by: Continuous integration test suites verifying hook interface contracts.
- Verified by: Peer code review for BaseHook subclass implementations.
- Violation handling: Pull requests lacking test_connection or proper exception handling are blocked from merging.
- Exception process: Hooks connecting to services that lack ping or metadata probing APIs may request an exemption via architectural review.
