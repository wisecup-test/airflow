---
version: 2
name: eec1ec5f-285e-4af1-a706-c439dbe72978-alibababasehook-integration-contract-architecture-operators-sensors-integrating-external-cloud-services
description: "AlibabaBaseHook Integration Contract Architecture: Operators Sensors Integrating External Cloud Services"
metadata:
  actual:
    adr_id: eec1ec5f-285e-4af1-a706-c439dbe72978
    status: accepted
    candidate_group_id: c3802e8f-7b68-4798-b1e4-6ea4907cdbb7
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# AlibabaBaseHook Integration Contract Architecture: Operators Sensors Integrating External Cloud Services

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/**`

## Context

- External cloud service integrations require secure credential resolution, consistent connection parameter extraction, and standardized administrative UI form definitions.
- Task execution components such as operators and sensors require decoupled access to external service clients to execute queries, monitor asynchronous jobs, and manage remote resource lifecycles.
- A unified base hook contract establishes shared authentication primitives, while dedicated service hooks implement service-specific API communication methods.

## Problem Statement

Integrating diverse external cloud services without a standardized contract leads to duplicated credential handling, inconsistent connection management, fragmented administrative UI definitions, and brittle job termination mechanics across operators and sensors.

## Decision

- **R-EEC1EC5F-001** MUST: Operators and sensors integrating with external cloud services MUST access external client operations exclusively through hook abstractions and SHOULD expose the hook instance via a cached property.

## Policy Block

In scope:

- All hooks, operators, sensors, and remote log handlers integrating with external Alibaba Cloud services.
- Credential extraction, connection form definitions, and client instantiation within the cloud provider package.

Out of scope:

- Internal orchestration core modules not interacting with external cloud vendor APIs.
- Standard utility functions operating purely on local filesystem paths or generic data types.

## Rationale

- Inheriting from a base hook contract ensures that credential parsing and connection retrieval logic are centralized and consistently enforced across all services.
- Encapsulating external client creation within hooks decouples workflow execution logic from external vendor SDK dependencies and transport protocols.
- Exposing standardized lifecycle and cancellation interfaces on hooks allows operators to reliably terminate remote cloud jobs upon task interruption.

## Consequences

Positive:

- Standardizes connection configuration, credential resolution, and authentication parsing across all cloud services.
- Encapsulates external cloud SDK client instantiation and network communication within dedicated hook contracts.
- Enables consistent task cancellation and remote resource termination handling across disparate cloud operator implementations.

Negative:

- Adds an intermediate abstraction layer between downstream tasks and underlying cloud vendor SDKs.
- Requires maintaining custom connection form widget definitions and UI field behaviors for administrative interfaces.
- Requires operators and sensors to coordinate state transitions and polling intervals explicitly through hook interfaces.

## Alternatives

- Directly instantiating external cloud SDK clients within operators and sensors (rejected)
  Rejected because: Bypasses centralized connection management, duplicates authentication extraction logic across tasks, and leaks external SDK client dependencies directly into workflow execution contexts.
  When valid: Never valid within the provider architecture, as all external API communication must flow through hook abstractions.
- Defining independent and decoupled credential parsing routines in every service hook (rejected)
  Rejected because: Causes credential parsing discrepancies, increases maintenance surface area, and breaks uniform connection form widget behavior in administrative interfaces.
  When valid: Only valid if an external service uses an entirely incompatible authentication mechanism that cannot conform to access key credentials or base connection parameters.

## Risks

- Missing connection parameters or invalid credentials in connection extras can cause runtime instantiation failures.
  Mitigation: Implement fallback decorators and comprehensive parameter validation in hooks to report clear configuration errors before client calls.
  Owner: engineering team
- External API rate limiting or network disconnects during cancellation calls could leave remote cloud jobs orphaned.
  Mitigation: Ensure cancellation handlers check client availability and catch transient network exceptions during termination requests.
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
- Concrete service hooks must implement get_connection_form_widgets and get_ui_field_behaviour when additional service parameters like project or endpoint are required.
- Operators monitoring asynchronous cloud jobs must configure polling intervals and evaluate terminal execution states through the hook contract before completing execution.

## Continuation Context

Verify commands:

- Discover and run the project static analysis checks to verify hook inheritance and method signatures across the provider package.
- Discover and execute the provider test runner to validate connection extraction, credential parsing, and operator lifecycle methods.

Accept when:

- The external cloud service hook and operator modules pass all unit and integration test suites discovered in the repository.
- All cloud service client interactions are encapsulated within hook classes inheriting the connection and credential contract.
- Operator on_kill implementations successfully trigger remote cancellation via the corresponding hook methods.

## Enforcement

- Verified by: Automated static analysis verifying hook inheritance and credential extraction method contracts.
- Verified by: Integration test suites exercising hook authentication, client instantiation, and operator execution workflows.
- Verified by: Code review by provider maintainers before merging new cloud service integrations.
- Violation handling: Pull requests introducing direct external SDK calls inside operators or sensors will fail continuous integration checks.
- Violation handling: Modules failing to derive credentials from connection configurations will be rejected during review.
- Exception process: Submit an architectural exception request detailing why the external cloud service cannot integrate via the base hook connection contract.
- Exception process: Obtain approval from the integration architecture team and document alternative security controls in the module documentation.
