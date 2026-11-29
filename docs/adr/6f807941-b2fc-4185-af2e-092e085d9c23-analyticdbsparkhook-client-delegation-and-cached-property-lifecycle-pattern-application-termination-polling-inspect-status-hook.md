---
version: 2
name: 6f807941-b2fc-4185-af2e-092e085d9c23-analyticdbsparkhook-client-delegation-and-cached-property-lifecycle-pattern-application-termination-polling-inspect-status-hook
description: "AnalyticDBSparkHook Client Delegation and Cached Property Lifecycle Pattern: Application Termination Polling Inspect Status Hook"
metadata:
  actual:
    adr_id: 6f807941-b2fc-4185-af2e-092e085d9c23
    status: accepted
    candidate_group_id: 3b44a5da-73b1-47de-af45-7bbaf86a5418
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# AnalyticDBSparkHook Client Delegation and Cached Property Lifecycle Pattern: Application Termination Polling Inspect Status Hook

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Airflow provider modules for Alibaba Cloud require coordinated interaction with AnalyticDB Spark remote services across execution operators and polling sensors.
- Directly embedding API transport, connection resolution, and polling mechanics inside individual operators and sensors causes logic duplication and parse-time connection side effects.
- AnalyticDBSparkHook centralizes cloud authentication, session monitoring, and state querying for AnalyticDB Spark workloads.

## Problem Statement

Interfacing with cloud services directly from operator execution and sensor polling methods duplicates connection negotiation, scatters state polling logic, and risks executing remote network requests during DAG parsing. A disciplined abstraction is required to encapsulate connection lifecycle, application monitoring, and cancellation routines behind a dedicated hook interface.

## Decision

- **R-6F807941-001** MUST: Application termination polling MUST inspect status using hook methods and evaluate completion against AnalyticDBSparkHook terminal state definitions rather than maintaining local state constants.

## Policy Block

In scope:

- Task operators and sensor classes within the provider package interacting with AnalyticDB Spark services.
- Lifecycle management, execution monitoring, and termination handling of AnalyticDB Spark workloads.

Out of scope:

- Provider modules interfacing with non-Spark cloud services.
- Standalone utility functions that do not execute within an orchestration task context.

## Rationale

- Using a dedicated hook separates cloud provider communication protocols from task orchestration and sensor scheduling concerns.
- Exposing the hook through a cached property prevents parse-time connection establishment and guarantees idempotent client access during task execution.
- Relying on hook state queries and terminal state definitions ensures consistent termination detection across both batch operators and asynchronous sensors.

## Consequences

Positive:

- Decouples orchestration flow, sensor polling, and task cancellation from low-level cloud client transport logic.
- Defers connection and credential resolution to worker runtime through lazy cached property initialization.
- Centralizes application status checks, log retrieval, and termination signaling within a single hook abstraction.

Negative:

- Operator and sensor behavior is tightly bound to the contract and state enumeration exposed by AnalyticDBSparkHook.
- Requires cached property lifecycle tracking across execution environments to avoid stale connection state during long-running worker tasks.

## Alternatives

- Direct client initialization inside operator execute and sensor poke methods (rejected)
  Rejected because: Duplicates connection negotiation and credential resolution across every operator and sensor, creating fragmented error handling and lifecycle leakage.
  When valid: Valid only for single-use standalone scripts that operate outside task orchestration frameworks.
- Eager instantiation of AnalyticDBSparkHook during operator and sensor constructor initialization (rejected)
  Rejected because: Forces connection resolution at DAG parse time rather than worker execution time, increasing metadata load and causing credential evaluation outside worker boundaries.
  When valid: Valid only when immediate connection validation is strictly mandated during workflow compilation.

## Risks

- Changes in remote API response formats could lead to unrecognized states if the hook enumeration diverges from remote service responses.
  Mitigation: Enforce comprehensive unit testing with mocked hook instances to cover all terminal and non-terminal state transitions.
  Owner: Engineering Team
- Improper connection configuration parameters could cause runtime execution failures during worker task startup.
  Mitigation: Ensure connection parameters default to standardized connection identifiers while allowing constructor overrides.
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
- Ensure cached property decorators are utilized so that the hook instance is created once per execution lifecycle and reused across execution, monitoring, and kill phases.
- Propagate connection identifier and region parameters from class constructors down to hook initialization without alteration.
- Rely on hook terminal state sets and state mapping enums to ensure consistent success and failure semantics across operators and sensors.

## Continuation Context

Verify commands:

- # Discover project test runner configuration and execute provider operator and sensor unit tests
- # Discover project linter configuration and verify absence of direct client instantiation outside hook classes

Accept when:

- Task execution and sensor polling pass all automated integration checks without direct client initialization outside AnalyticDBSparkHook.
- All operators and sensors instantiate AnalyticDBSparkHook through cached property accessors passing standard connection and region arguments.
- Application state evaluation and termination delegation strictly utilize hook state queries and terminal state definitions.

## Enforcement

- Verified by: Static code analysis checking that operator and sensor classes delegate cloud calls to hook properties.
- Verified by: Peer code review for all new and modified provider operators and sensors.
- Verified by: Automated continuous integration test suites validating execution and sensor poke contracts.
- Violation handling: Pull requests failing to route service interaction through the hook abstraction are blocked from merging.
- Violation handling: Direct client imports or inline API transport calls in operator or sensor modules trigger automated linter failures.
- Violation handling: Non-compliant classes must be refactored to consume AnalyticDBSparkHook before acceptance.
- Exception process: Submit an architectural variance request documenting technical constraints preventing hook delegation.
- Exception process: Obtain approval from provider module maintainers and security architecture review.
- Exception process: Document the temporary deviation and register tracking issues for upstream hook feature parity.
