---
version: 2
name: a5f4c5ba-7f07-4b82-8c09-809222cb759e-runtime-framework-compatibility-verification-with-packaging-version-developers-inspect-authoritative-dependency-lock-artifact
description: "Runtime Framework Compatibility Verification with packaging.version: Developers Inspect Authoritative Dependency Lock Artifact"
metadata:
  actual:
    adr_id: a5f4c5ba-7f07-4b82-8c09-809222cb759e
    status: accepted
    candidate_group_id: ee40c3a3-90d1-4d0c-9fb8-fe728f77e90f
    evidence:
      source: deep
  scope:
    root: providers/apache/kylin
    paths:
      - src/airflow/providers/apache/kylin/**
---

# Runtime Framework Compatibility Verification with packaging.version: Developers Inspect Authoritative Dependency Lock Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kylin`

Applies to:
- `src/airflow/providers/apache/kylin/**`

## Context

- Extension provider modules integrate directly with a core host framework whose APIs and behavioral contracts evolve across releases.
- Host runtime environments may run versions below the required threshold, causing unpredictable execution failures if unvalidated.
- Ad-hoc string parsing and custom version comparisons fail to reliably handle specification-compliant version identifiers containing pre-release or metadata tags.
- The project adopts packaging.version to formalize version parsing and enforce explicit compatibility boundaries at module initialization.

## Problem Statement

Provider modules that depend on features introduced in specific releases of a host framework can fail cryptically during execution when deployed in environments with older core installations. Without a standardized and reliable version comparison mechanism, package initialization cannot predictably guard against incompatible host runtimes.

## Decision

- **R-A5F4C5BA-001** MUST: Developers MUST inspect the authoritative dependency lock artifact in the repository to verify the resolved version of packaging.version and validate that all invoked APIs exist in that version prior to implementation.

## Policy Block

In scope:

- Module initialization and compatibility layers within extension provider packages that depend on host framework runtime capabilities.

Out of scope:

- Internal provider module logic that does not interface across host framework version boundaries or perform runtime compatibility gating.

## Rationale

- Using packaging.version ensures compliant parsing of specification-defined version strings, eliminating regressions caused by custom parsing heuristics.
- Validating host framework versions at module initialization allows fail-fast error signaling before deep execution flows encounter missing features.
- Extracting the base_version attribute via packaging.version normalizes build metadata and pre-release identifiers, ensuring reliable boundary enforcement.

## Consequences

Positive:

- Prevents cryptic execution failures by failing fast during initialization when runtime host versions do not meet compatibility constraints.
- Standardizes version parsing and comparison across provider modules using specification-compliant abstractions rather than fragile heuristics.
- Ensures pre-release and development builds are evaluated consistently against base version boundaries.

Negative:

- Introduces an explicit runtime dependency on packaging.version across all provider modules performing compatibility validation.
- Prevents provider module initialization entirely when host runtime versions do not meet minimum requirements, requiring an environment upgrade.

## Alternatives

- Ad-hoc string splitting and manual integer tuple comparison (rejected)
  Rejected because: Custom string splitting does not conform to standardized version specifications and fails when encountering pre-release, post-release, or build metadata tags.
  When valid: Valid only in minimal runtime environments lacking dependency support where version identifiers strictly follow single-digit schemes.
- Deferred dynamic attribute and API inspection via try-except blocks (rejected)
  Rejected because: Feature detection defers incompatibility errors to runtime execution paths rather than failing fast at module load time.
  When valid: Valid when optional features can degrade gracefully without breaking primary provider capabilities.

## Risks

- Provider packages fail to import in environments running older host versions, blocking users unaware of version constraints.
  Mitigation: Emit clear RuntimeError messages explicitly stating the required minimum host version alongside the detected host version.
  Owner: engineering team
- Behavioral differences across releases of packaging.version could result in unexpected comparison outcomes.
  Mitigation: Adhere to the lock-version grounding process to ensure the resolved version and documented parsing semantics of packaging.version are validated.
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
- Define reusable version compatibility contracts that encapsulate packaging.version.parse and return structured version representations for uniform consumption across provider modules.
- Execute runtime framework version validation during module initialization to halt incompatible execution before downstream operations run.

## Continuation Context

Verify commands:

- Discover the project test runner from the repository configuration and execute test suites covering module initialization and version compatibility contracts.
- Discover the repository static analysis and linting configuration to verify that packaging.version imports and calls adhere to architectural constraints.

Accept when:

- All test cases verifying module initialization and version parsing contracts pass successfully.
- Import verification confirms that a RuntimeError is raised when the host framework runtime version is lower than the configured minimum threshold.

## Enforcement

- Verified by: Automated continuous integration test suites evaluating module initialization under multiple host framework runtime versions.
- Verified by: Peer code review auditing module initialization logic and version parsing implementations.
- Violation handling: Pull requests introducing manual string-based version comparisons or omitting initialization compatibility guards will be rejected during review.
- Exception process: Exceptions require formal review and approval by the architecture review team with documented justification demonstrating why standard version parsing cannot be used.
