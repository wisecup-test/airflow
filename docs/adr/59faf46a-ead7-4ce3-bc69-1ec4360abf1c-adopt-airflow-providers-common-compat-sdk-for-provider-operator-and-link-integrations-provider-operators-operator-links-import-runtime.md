---
version: 2
name: 59faf46a-ead7-4ce3-bc69-1ec4360abf1c-adopt-airflow-providers-common-compat-sdk-for-provider-operator-and-link-integrations-provider-operators-operator-links-import-runtime
description: "Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operators Operator Links Import Runtime"
metadata:
  actual:
    adr_id: 59faf46a-ead7-4ce3-bc69-1ec4360abf1c
    status: accepted
    candidate_group_id: aa69fe9b-edc9-4508-b15d-28ee8166f9f3
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adopt airflow.providers.common.compat.sdk for Provider Operator and Link Integrations: Provider Operators Operator Links Import Runtime

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Provider packages provide integrations with external cloud services through custom operators and UI navigation links.
- Direct dependency on internal platform execution primitives causes compatibility issues when runtime interfaces evolve across platform releases.
- Adopting the compatibility SDK layer normalizes how operators invoke execution hooks and how operator links access task instance metadata.

## Problem Statement

Direct coupling of provider operators and operator links to core platform runtime internals causes integration fragility and breaks compatibility when upgrading platform dependencies. A standardized compatibility interface is required to isolate provider extensions from core runtime changes.

## Decision

- **R-59FAF46A-001** MUST: Provider operators and operator links MUST import runtime execution primitives and context structures exclusively from airflow.providers.common.compat.sdk and airflow.sdk rather than internal platform core namespaces.

## Policy Block

In scope:

- All operator implementations within provider integration packages.
- All operator link implementations persisting or retrieving task instance metadata in provider packages.

Out of scope:

- Core platform runtime scheduler and execution engine implementations.
- Standalone utility libraries that do not interface with task execution or link resolution contracts.

## Rationale

- The pattern evidence demonstrates consistent adoption of airflow.providers.common.compat.sdk and airflow.sdk across operator link definitions and operator execution routines.
- Standardizing on compatibility SDK primitives preserves clean architectural boundaries between cloud provider integrations and runtime orchestration internals.
- Using BaseOperatorLink with XCom persistence protocols provides a uniform mechanism for task execution tracking without leaking core engine structures into provider code.

## Consequences

Positive:

- Decouples provider operators and links from platform runtime churn across different platform versions.
- Establishes consistent contracts for task instance context handling and metadata persistence across provider packages.
- Facilitates modular maintenance and isolated testing of provider operators by routing cloud service interactions through hook boundaries.

Negative:

- Introduces an intermediate dependency layer that must be maintained and tracked across dependency resolution artifacts.
- Restricts direct access to newly introduced core internal features until they are formally exposed through the compatibility SDK layer.

## Alternatives

- Import execution primitives directly from core runtime namespaces (rejected)
  Rejected because: Tightly couples provider extensions to core platform internal changes across releases, causing runtime breakage upon core interface updates.
  When valid: Valid only when developing internal core modules where compatibility shims are unnecessary.
- Implement proprietary vendor-specific context and state retrieval shims inside each provider package (rejected)
  Rejected because: Duplicates cross-version compatibility logic and introduces inconsistent lifecycle behavior across provider packages.
  When valid: Valid only if the platform compatibility SDK does not support a required runtime environment.

## Risks

- Compatibility SDK abstractions may lag behind new runtime capabilities introduced in the core platform.
  Mitigation: Track resolved dependency versions in repository lock artifacts and verify interface parity in testing environments.
  Owner: engineering team
- Developers may inadvertently introduce direct imports from internal core namespaces rather than the compatibility layer.
  Mitigation: Enforce static analysis import boundaries in continuous integration workflows.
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
- Isolate external cloud API calls inside provider hooks rather than directly within operator execute bodies.
- Ensure custom operator links handle missing XCom values gracefully by returning an empty string when target metadata is absent.

## Continuation Context

Verify commands:

- Find and execute the repository test suite to verify provider operator execution and link resolution contracts.
- Execute the repository static analysis suite to verify that provider imports route exclusively through compatibility SDK modules.

Accept when:

- All provider operators successfully inherit from BaseOperator and delegate external operations to dedicated hook abstractions.
- All custom navigation links implement BaseOperatorLink and retrieve or persist link values via standard context and XCom mechanisms.
- Static analysis and test suites verify that imports route through the compatibility SDK modules without direct core internal couplings.

## Enforcement

- Verified by: Automated static analysis scanning imports in provider modules for direct references to non-SDK platform internals.
- Verified by: Automated test suite execution validating operator execution and link resolution contracts.
- Verified by: Peer code review for all new and modified provider components.
- Violation handling: Static analysis violations block pull request integration in automated pipelines.
- Violation handling: Code containing unapproved direct imports to internal core modules must be refactored to use the compatibility SDK before approval.
- Exception process: Exceptions must be documented with an architectural justification demonstrating that the compatibility SDK lacks a necessary capability.
- Exception process: Exception requests require review and sign-off by provider module maintainers before merge.
