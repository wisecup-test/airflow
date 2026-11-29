---
version: 2
name: 4f04badb-5db3-40b7-aa7e-6e2d5a2df625-osshook-client-adapter-for-alibaba-cloud-oss-integration-sensor-operator-implementations-normalize-object-identification
description: "OSSHook Client Adapter for Alibaba Cloud OSS Integration: Sensor Operator Implementations Normalize Object Identification"
metadata:
  actual:
    adr_id: 4f04badb-5db3-40b7-aa7e-6e2d5a2df625
    status: accepted
    candidate_group_id: 70979661-c92a-41e5-94b1-3c2416aaa175
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# OSSHook Client Adapter for Alibaba Cloud OSS Integration: Sensor Operator Implementations Normalize Object Identification

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Storage sensor operators within cloud provider packages require recurring polling mechanisms to verify the existence of remote objects
- Directly embedding external client configuration, authentication handling, and network calls within sensor execution cycles couples workflow orchestration logic to third-party communication details
- Centralizing Alibaba Cloud OSS connectivity within an internal hook abstraction layer enables consistent credential resolution and endpoint configuration
- Historical implementations used imperative hook getter methods, necessitating modern property caching patterns to prevent repeated instantiation during polling iterations

## Problem Statement

Without a dedicated client abstraction module, sensor operators interacting with Alibaba Cloud OSS duplicate connection retrieval, authentication parsing, and URI normalization logic, leading to inconsistent error handling, inefficient client reinstantiation during poke cycles, and tight coupling between workflow tasks and transport protocols.

## Decision

- **R-4F04BADB-001** MUST: Sensor and operator implementations MUST normalize object identification arguments by accepting either a complete URI scheme or separate bucket and key identifiers, and MUST validate mutual exclusivity between full resource URIs and distinct bucket parameters before invoking OSSHook.

## Policy Block

In scope:

- All sensor operators, hooks, and tasks within the Alibaba Cloud provider package that communicate with Alibaba Cloud OSS
- Components performing storage state validation, object polling, or bucket key resolution

Out of scope:

- Providers or components interacting with non-Alibaba storage services
- Core orchestration scheduler loops that do not execute remote cloud operations

## Rationale

- Encapsulating Alibaba Cloud OSS communication inside OSSHook ensures credential discovery and endpoint resolution logic are centralized rather than duplicated across individual sensors
- Using a cached property for hook ensures the underlying client instance is created lazily on demand and reused across evaluation cycles without repeated connection overhead
- Enforcing uniform resource URI parsing between bucket names and keys ensures clear parameter contracts and prevents configuration collisions across sensor tasks

## Consequences

Positive:

- Decouples task scheduling and sensor polling loops from external SDK client configurations and transport mechanics
- Eliminates redundant client initialization overhead across repeated sensor evaluation cycles via cached property access
- Standardizes connection identifier lookup and authentication extraction across all Alibaba Cloud OSS interactions

Negative:

- Introduces an intermediate layer of abstraction between sensor operators and underlying client transport APIs
- Requires strict adherence to parameter normalization semantics to avoid runtime argument validation errors

## Alternatives

- Direct Third-Party Client Invocation in Sensor Operators (rejected)
  Rejected because: Instantiating external cloud SDK clients directly within sensor operators scatters connection handling and credential extraction across task definitions, leading to code duplication and maintenance hazards
  When valid: Only viable in isolated single-script prototypes where connection pooling and standardized configuration management are absent
- Imperative Factory Method Hook Access (rejected)
  Rejected because: Calling imperative hook factory methods on every polling tick risks instantiating redundant client connections and fails to guarantee deterministic caching
  When valid: Valid when dynamic hook reconfiguration is explicitly required between successive polling executions

## Risks

- Ambiguous object path specifications leading to validation failures during URI decomposition
  Mitigation: Validate mutual exclusivity between full resource URIs and distinct bucket name parameters during input initialization
  Owner: engineering team
- Stale or unauthenticated connections if underlying connection credentials expire during protracted sensor polling intervals
  Mitigation: Ensure connection resolution retrieves dynamic credentials via the central hook connection manager on re-authentication triggers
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
- When authoring new cloud storage operators, expose hook access via cached properties and avoid re-instantiating the hook within execution bodies
- Normalize all bucket and key inputs using URI parsing utilities prior to passing parameters to internal hook methods

## Continuation Context

Verify commands:

- Discover and run the project's static analysis test suite covering provider modules to ensure type annotations and parameter contracts conform to specifications
- Execute the project's unit test runner targeting cloud storage sensor and hook suites to verify parameter normalization and deprecation warning emission
- Run the project's integration test suite to validate hook connection resolution and remote key existence evaluation against test endpoints

Accept when:

- Sensor execution verifies key presence using the cached hook without throwing parameter validation errors
- Deprecation warnings are emitted when legacy hook getter methods are invoked
- All unit and static analysis tests for cloud storage providers pass with zero failures

## Enforcement

- Verified by: Automated continuous integration test pipelines verifying provider test suites
- Verified by: Architectural and peer code review inspecting operator inheritance and hook usage patterns
- Violation handling: Pull requests containing direct external client calls or deprecated hook accessors are blocked pending remediation
- Violation handling: Static analysis violations cause continuous integration build failure
- Exception process: Exceptions must be submitted via architectural review with documented justification for custom client initialization
