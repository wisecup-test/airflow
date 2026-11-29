---
version: 2
name: 730ee1e2-f007-49d7-9d55-3224f86ab154-adoption-of-airflow-providers-common-compat-sdk-for-cross-version-provider-compatibility-consumers-discover-project-dependency-manifest-resolved
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Consumers Discover Project Dependency Manifest Resolved"
metadata:
  actual:
    adr_id: 730ee1e2-f007-49d7-9d55-3224f86ab154
    status: accepted
    candidate_group_id: 2aca5fa1-ce79-4254-89b0-c8d9c1e0e638
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Consumers Discover Project Dependency Manifest Resolved

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Provider modules such as operators, sensors, transfers, and plugins must operate reliably across differing core platform versions.
- Directly binding provider classes to evolving core runtime interfaces creates runtime fragility and breaks portability.
- A centralized compatibility module allows provider components to consume stable SDK primitives while isolating platform variance.

## Problem Statement

Provider components that interface with external data sources frequently encounter differing runtime signatures, helper utilities, and context structures across execution environments. Without a standardized compatibility layer, individual operators and sensors implement fragmented version checks and duplicate shims, increasing maintenance overhead and the risk of runtime incompatibility.

## Decision

- **R-730EE1E2-001** MUST: Consumers MUST discover the project dependency manifest and resolved lock artifact to verify the authoritative version of all external and shared libraries before implementing provider integrations.

## Policy Block

In scope:

- All operators, sensors, transfers, and plugins within provider integration packages.
- Shared compatibility shims and version-adaptation helper functions within provider namespaces.

Out of scope:

- Core platform internal engines that do not depend on external provider modules.
- Third-party client libraries that maintain self-contained compatibility mechanisms.

Exceptions:

- **EX-20-001** A provider component requires an experimental low-level kernel interface not yet supported by the compatibility SDK.
  Approval: Provider architecture maintainers approval required.
  Documentation: Document the uncovered API surface and submit a tracking request to integrate it into the compatibility module.

## Rationale

- Empirical evidence across provider sensors, transfers, plugins, and operators confirms reliance on airflow.providers.common.compat.sdk as the unifying interface for platform adaptation.
- Consolidating cross-version shims within a dedicated compatibility module ensures predictable behavior and simplifies runtime upgrades.
- Standardizing on a single compatibility SDK eliminates diverging implementations of context normalization and version checking.

## Consequences

Positive:

- Centralizes runtime version mediation and compatibility utilities into a dedicated, reusable module.
- Eliminates redundant conditional runtime checks and diverging shims across operators, transfers, and sensors.
- Facilitates cross-version provider portability without breaking backwards compatibility.

Negative:

- Establishes a shared dependency across provider components that must be maintained and synchronized.
- Requires provider authors to understand compatibility module interfaces rather than calling core platform APIs directly.

## Alternatives

- Direct import of core runtime platform internals without an intermediate compatibility layer (rejected)
  Rejected because: Tightly couples provider operators and sensors to specific runtime versions, causing failures across heterogeneous environments.
  When valid: When developing isolated single-environment plugins strictly bounded to a single immutable runtime.
- Decentralized, per-module bespoke compatibility shims within individual operator and sensor files (rejected)
  Rejected because: Leads to duplicated version detection logic and divergent maintenance across provider modules.
  When valid: When an integration requires isolated, one-off logic not shared across any other provider component.

## Risks

- Modifications to the shared compatibility SDK could inadvertently break dependent provider operators and sensors.
  Mitigation: Maintain rigorous cross-version automated test suites validating compatibility SDK interfaces against supported runtime matrix targets.
  Owner: engineering team
- Developers may bypass the compatibility module and reintroduce direct runtime bindings.
  Mitigation: Implement automated import analysis in the continuous integration pipeline to flag unauthorized core imports.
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
- Audit existing provider operators, sensors, and transfer classes to replace bespoke version branching with shared compatibility utilities.
- Ensure that newly added provider modules import compatibility symbols exclusively from the designated compatibility package.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis suite to verify that all provider modules reference the compatibility module rather than direct internal runtime interfaces.
- Discover and run the project test execution suite across configured compatibility environments to validate module behavior.

Accept when:

- All provider modules import compatibility primitives through airflow.providers.common.compat.sdk without unmediated direct core runtime imports.
- Automated verification checks pass across all supported execution targets without import errors or compatibility warnings.

## Enforcement

- Verified by: Automated static analysis and import inspection in the continuous integration pipeline.
- Verified by: Peer architectural review on all changes modifying provider integration boundaries.
- Violation handling: Static analysis failures block merging of code containing unmediated core runtime imports.
- Violation handling: Violations require refactoring to route compatibility operations through airflow.providers.common.compat.sdk.
- Exception process: Submit an architectural exception request documenting the specific runtime feature missing from the compatibility SDK.
- Exception process: Implement a temporary workaround bounded by an issue tracker reference until the shared compatibility module incorporates the capability.
