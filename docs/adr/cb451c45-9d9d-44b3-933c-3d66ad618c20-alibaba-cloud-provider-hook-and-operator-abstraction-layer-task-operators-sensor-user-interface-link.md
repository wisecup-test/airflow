---
version: 2
name: cb451c45-9d9d-44b3-933c-3d66ad618c20-alibaba-cloud-provider-hook-and-operator-abstraction-layer-task-operators-sensor-user-interface-link
description: "Alibaba Cloud Provider Hook and Operator Abstraction Layer: Task Operators Sensor User Interface Link"
metadata:
  actual:
    adr_id: cb451c45-9d9d-44b3-933c-3d66ad618c20
    status: accepted
    candidate_group_id: e74e2dfa-6bd5-434a-a998-873e5d22c481
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook and Operator Abstraction Layer: Task Operators Sensor User Interface Link

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- The cloud provider integration package coordinates with diverse remote services including object storage, distributed SQL engines, and serverless compute frameworks.
- Workflow tasks require reliable access to authentication secrets and connection parameters defined centrally within the platform environment.
- Direct coupling of third-party service client libraries within task operators produces duplicated connection resolution logic, brittle lifecycle control, and complex test harnesses.

## Problem Statement

Directly embedding cloud service API client setup, authentication credentials retrieval, and execution polling inside workflow operators leads to duplicated connection management code, inconsistent error handling, and rigid coupling that complicates testing and maintenance across cloud service integrations.

## Decision

- **R-CB451C45-001** MUST: All task operators, sensor operators, and user interface link extensions integrating with Alibaba Cloud services MUST delegate remote API communications, authentication credential resolution, and client lifecycle management exclusively to dedicated hook implementations deriving from AlibabaBaseHook or BaseHook.

## Policy Block

In scope:

- All operators, sensors, hooks, and user interface link extensions within the Alibaba Cloud provider integration package.

Out of scope:

- Core orchestration engine internals and distinct cloud provider modules maintaining separate driver architectures.

## Rationale

- Encapsulating Alibaba Cloud SDK clients within dedicated hook classes ensures uniform authentication, connection caching, and configuration resolution across all downstream tasks.
- Separating operator execution logic from connection handling enables independent testing of task sequencing and client communication protocols.
- Standardizing hook interfaces allows operators, sensors, and UI extensions to share connection definitions without code duplication or leakage of service credentials.

## Consequences

Positive:

- Provides a centralized, reusable abstraction layer for cloud credentials and API client configurations.
- Simplifies operator and sensor implementations by delegating polling, state translation, and error wrapping to specialized hooks.
- Ensures consistent lifecycle handling including task termination and remote resource cleanup when tasks are aborted.

Negative:

- Introduces an additional abstraction layer requiring developers to maintain both a hook and an operator for new service integrations.
- Requires maintenance of connection widget configurations and field mappings across evolving user interface schemas.

## Alternatives

- Direct SDK Client Instantiation Inside Operator Execution Methods (rejected)
  Rejected because: Coupling cloud SDK clients directly to task operators duplicates authentication parsing, fragments connection lifecycle management, and severely impedes unit testing without live service connections.
  When valid: One-off script executions or isolated throwaway prototypes that do not integrate with the shared connection and secrets infrastructure.
- Monolithic Multi-Service Provider Hook (rejected)
  Rejected because: Combining distinct cloud services such as object storage, distributed SQL computing, and managed Spark into a single hook violates single responsibility and creates unmanageable dependency bloat.
  When valid: Lightweight cloud providers offering only a single unified API endpoint with shared query semantics.

## Risks

- Inconsistent error translation across diverse cloud SDK exceptions could lead to unexpected task retry behavior.
  Mitigation: Catch downstream client exceptions within hook methods and translate them into standardized provider workflow exceptions with contextual error logging.
  Owner: Cloud Provider Engineering Team
- Credential exposure or mismanagement through extras dictionary parsing in connection definitions.
  Mitigation: Enforce password field masking in UI connection widgets and restrict credential extraction to dedicated authentication helper routines.
  Owner: Security and Cloud Provider Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Hook classes must encapsulate all connection extra JSON parsing and raise descriptive platform exceptions when mandatory parameters are missing.
- Operators and sensors should declare hook access via cached properties to avoid repeated connection lookup overhead during poke or execute iterations.
- Remote execution operators must wire task cancellation triggers to explicit client termination routines on the hook to avoid orphaned cloud resources.

## Continuation Context

Verify commands:

- Discover and execute the repository test runner targeting the provider hook and operator test suites to validate client encapsulation and credential parsing.
- Discover and execute the repository static analysis and type checking suite against the provider package to verify contract adherence between hooks, operators, and sensors.
- Discover and execute the repository linting and code style inspection suite to ensure provider classes conform to architectural boundary conventions.

Accept when:

- All provider unit and integration test suites pass without errors or unauthorized direct client instantiations.
- Static type analysis confirms that all operators and sensors interface with external services exclusively through typed hook properties.
- Task cancellation handlers successfully invoke hook-level termination methods during simulated task abort scenarios.

## Enforcement

- Verified by: Automated test suites validating task hook delegation and mock-based client interaction contracts.
- Verified by: Static analysis rules prohibiting direct external cloud client imports within operator and sensor modules.
- Verified by: Peer code review verification during provider integration pull requests.
- Violation handling: Pull requests containing direct SDK client instantiations or unabstracted connection parsing will be blocked by automated checks.
- Violation handling: Existing violations identified during auditing must be refactored into the corresponding hook interface before release cut.
- Exception process: Proposals to bypass hook abstractions must be submitted via an architecture review issue detailing unique runtime constraints.
- Exception process: Temporary exemptions require sign-off from the provider maintainers and must be tracked with a remediation milestone.
