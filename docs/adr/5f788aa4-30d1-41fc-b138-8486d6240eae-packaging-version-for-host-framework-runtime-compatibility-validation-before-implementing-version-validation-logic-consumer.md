---
version: 2
name: 5f788aa4-30d1-41fc-b138-8486d6240eae-packaging-version-for-host-framework-runtime-compatibility-validation-before-implementing-version-validation-logic-consumer
description: "packaging.version for Host Framework Runtime Compatibility Validation: Before Implementing Version Validation Logic Consumer"
metadata:
  actual:
    adr_id: 5f788aa4-30d1-41fc-b138-8486d6240eae
    status: accepted
    candidate_group_id: 794f446b-2319-49ce-8158-2ca5402ed120
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/**
---

# packaging.version for Host Framework Runtime Compatibility Validation: Before Implementing Version Validation Logic Consumer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/**`

## Context

- Provider extensions depend on capabilities and interfaces provided by core host framework releases.
- Discrepancies between installed core framework releases and provider expectations cause runtime failures when unsupported versions are executed.
- Standardized semantic version parsing library packaging.version provides reliable comparison logic across standard, post-release, and pre-release version specifications.

## Problem Statement

Provider packages extending a host framework require predictable runtime enforcement of host version prerequisites. String-based version comparisons or ad-hoc splitting fail on release identifiers and pre-releases, risking runtime attribute errors and silent incompatibilities when installed against unsupported core framework releases.

## Decision

- **R-5F788AA4-001** MUST: Before implementing version validation logic, the consumer MUST inspect the repository lock or resolution artifact to confirm the exact resolved version of the packaging library and verify its API availability.

## Policy Block

In scope:

- Provider extension modules that declare minimum host framework version requirements
- Compatibility helper modules that parse and compare framework semantic versions

Out of scope:

- Internal modules with no dependency on host framework release boundaries
- Standalone utility modules that operate independently of host framework versions

## Rationale

- Parsing version strings through packaging.version ensures compliant semantic version and release tag handling, eliminating edge cases common in naive string splitting.
- Enforcing compatibility constraints at module initialization prevents silent failures and runtime exceptions occurring downstream during task execution.
- Encapsulating version tuple extraction in reusable compatibility utilities centralizes host version boundary definitions across extension packages.

## Consequences

Positive:

- Reliable detection and immediate failure reporting when running against incompatible host framework releases.
- Standardized version comparison semantics compliant with specification standards across provider packages.
- Centralized compatibility logic that reduces boilerplate and inconsistencies across extension modules.

Negative:

- Direct dependency on the packaging library across all provider packages performing runtime checks.
- Slight overhead during package initialization from parsing version strings at import time.

## Alternatives

- Native string parsing and tuple splitting of version strings (rejected)
  Rejected because: Fails to correctly parse pre-release identifiers, post-releases, and complex semantic version schemes, leading to false compatibility failures.
  When valid: Only in environments with strictly constrained dependencies where semantic version parsing is guaranteed to follow basic single-digit formats.
- Relying purely on package manager dependency declarations without runtime enforcement (rejected)
  Rejected because: Fails to catch environment drift or conflicts introduced by editable installations, wheel overrides, or dynamic plugin loading.
  When valid: When deployment environments guarantee strictly immutable and verified package sets prior to execution.

## Risks

- API discrepancies across major releases of the parsing library if version bounds drift.
  Mitigation: Pin and verify lockfile resolutions and use standardized parse and Version APIs.
  Owner: engineering team
- Module import failures occurring before logging or telemetry subsystems are initialized.
  Mitigation: Ensure descriptive RuntimeError exceptions clearly identify the package and required framework baseline.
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
- Extract version comparison routines into dedicated compatibility helper functions such as get_base_airflow_version_tuple to promote reusability across provider components.
- Always parse both the target baseline and the active runtime version string using packaging.version.parse before conducting comparison operations.

## Continuation Context

Verify commands:

- # Discover repository test runner and execute compatibility verification test suite
- # Discover static analysis tools to check version comparison conventions

Accept when:

- Compatibility helper functions accurately parse and evaluate runtime version boundaries against expected baselines.
- Package initializers raise descriptive RuntimeError exceptions when simulated runtime versions fall below required baselines.
- All automated test suites and compatibility test cases pass without errors.

## Enforcement

- Verified by: Automated test suites executing version compatibility matrices
- Verified by: Static analysis checks identifying non-standard version parsing patterns
- Verified by: Code review validation for new provider packages
- Violation handling: Pull requests containing custom or ad-hoc version string comparisons will be rejected
- Violation handling: Modules failing to enforce minimum framework versions at initialization will require revision
- Exception process: Exceptions must be documented with an architectural justification approved by the engineering maintainers
