---
version: 2
name: 3669bed8-2f7e-47f0-b87a-f69cb17e61d7-kylinpy-client-abstraction-with-asynchronous-polling-in-kylincubeoperator-when-adopting-versioned-external-client-dependencies
description: "kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: When Adopting Versioned External Client Dependencies"
metadata:
  actual:
    adr_id: 3669bed8-2f7e-47f0-b87a-f69cb17e61d7
    status: accepted
    candidate_group_id: 20437e6e-d6a2-401f-ac67-c1ef40f8596e
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/operators/**
---

# kylinpy Client Abstraction with Asynchronous Polling in KylinCubeOperator: When Adopting Versioned External Client Dependencies

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kylin`

Applies to:
- `src/airflow/providers/apache/kylin/operators/**`

## Context

- Apache Kylin operations including cube building, refreshing, and merging are long-running asynchronous processes executed on external clusters
- Client interaction requires coordinating invocation commands through the kylinpy client library and tracking job identifiers to completion
- Managing external client lifecycles directly within pipeline operators necessitates standardized parameter transformation, job identification extraction, and status polling

## Problem Statement

Triggering external analytical cube builds without a coordinated tracking abstraction leads to disconnected execution where tasks return before processing completes or fail silently without monitoring terminal error states.

## Decision

- **R-3669BED8-001** MUST: When adopting versioned external client dependencies, the implementation MUST inspect the repository lock artifact to determine and adhere to the exact resolved library version before invoking client methods.

## Policy Block

In scope:

- Execution of Apache Kylin cube maintenance and build operations within task operators
- Asynchronous external client polling for long-running analytical jobs

Out of scope:

- Direct relational database query execution
- Short-lived synchronous REST API requests that do not produce external job identifiers

## Rationale

- Encapsulating kylinpy interactions inside an operator and hook boundary isolates external protocol details from workflow authoring logic
- Tracking job identifiers asynchronously with configurable timeouts prevents orphaned operator tasks and guarantees deterministic workflow state transitions
- Validating supported invoke commands before dispatch prevents invalid remote calls and provides early failure feedback

## Consequences

Positive:

- Centralizes cube management command validation and timestamp normalization behind a standardized operator boundary
- Guarantees visibility into remote job completion and explicit failure detection through status polling
- Enables declarative configuration of timeout intervals and eager error statuses across workflows

Negative:

- Worker execution threads remain occupied while waiting on remote completion during tracking intervals
- Direct dependency on external client library interfaces risks failure if upstream response structures change

## Alternatives

- Fire-and-forget external job dispatch without status polling (rejected)
  Rejected because: Downstream tasks would execute before cube computation finishes, leading to data integrity failures
  When valid: Workflows where downstream dependencies do not rely on the immediate completion of cube builds
- Direct unabstracted HTTP requests without the kylinpy client library (rejected)
  Rejected because: Increases boilerplate maintenance and bypasses existing authentication and connection management logic
  When valid: Environments where external client libraries cannot be packaged or installed

## Risks

- Worker resource starvation from long-running polling loops blocking worker execution slots
  Mitigation: Configure conservative timeout thresholds and appropriate polling intervals to balance responsiveness and resource utilization
  Owner: Data Engineering Team
- Uncaught remote schema or API variations in client response structures causing missing job identifier errors
  Mitigation: Validate response dictionary contents before entering polling cycles and raise descriptive exceptions when identifiers are missing
  Owner: Platform Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the project configuration files to ensure connection credentials and endpoints are correctly mapped to hook initializers
- Ensure timestamp parameters are converted to milliseconds before transmitting time range boundaries to client endpoints

## Continuation Context

Verify commands:

- Discover the project test runner and execute unit tests targeting external client operator contracts
- Discover the project static type checker and run type verification on operator parameter definitions
- Discover the project linter and execute style and convention checks against provider operators

Accept when:

- All unit tests exercising operator command validation and mock job polling complete with zero failures
- Static analysis validates interface compliance without typing or signature errors

## Enforcement

- Verified by: Continuous integration test suites verifying operator execution paths against mocked client interfaces
- Verified by: Peer code review auditing external client boundaries and timeout handling
- Violation handling: Pull requests omitting client response validation or asynchronous timeout bounds must be rejected
- Violation handling: Direct unabstracted HTTP calls bypassing provider hooks are flagged for remediation
- Exception process: Exceptions require documented architecture review and formal sign-off from platform engineering leads
