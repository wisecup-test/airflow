---
version: 2
name: 5543186d-f447-4599-bad4-5ca0f9eca2d5-packaging-version-adoption-for-runtime-framework-version-compatibility-before-introducing-altering-versioned-dependency-assertions
description: "packaging.version Adoption for Runtime Framework Version Compatibility: Before Introducing Altering Versioned Dependency Assertions"
metadata:
  actual:
    adr_id: 5543186d-f447-4599-bad4-5ca0f9eca2d5
    status: accepted
    candidate_group_id: 98ff548b-218d-4cb0-9e5f-5d9e2512d79d
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# packaging.version Adoption for Runtime Framework Version Compatibility: Before Introducing Altering Versioned Dependency Assertions

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- Provider packages interface with an evolving host framework and require minimum framework API capabilities to function correctly.
- Ad hoc version string comparisons or manual tuple slicing fail on semantic versioning nuances, including pre-release tags, post-releases, and multi-digit segment increments.
- Validating host framework versions at package import time provides deterministic fail-fast behavior when incompatible runtime environments are detected.
- Standardizing on packaging.version ensures compliant semantic version comparison and uniform version normalization across all extension packages.

## Problem Statement

Provider packages risk encountering cryptic runtime errors, missing attribute exceptions, or corrupted runtime state when executed against unsupported host framework versions. Without standardized semantic version parsing and early import-time compatibility checks, version comparisons across pre-release and multi-digit release boundaries produce incorrect compatibility decisions.

## Decision

- **R-5543186D-001** MUST: Before introducing or altering versioned dependency assertions, developers MUST verify the dependency declaration against the repository lock resolution artifact to ground target version constraints.

## Policy Block

In scope:

- All provider package initialization modules and extension entry points interfacing with host framework capabilities.
- Internal compatibility modules performing version normalization or runtime environment capability checks.

Out of scope:

- Standalone utility libraries that operate independently of host framework runtime versions.
- Build-time packaging metadata definitions managed strictly by repository packaging configuration.

## Rationale

- The packaging.version module adheres strictly to standardized semantic versioning specifications, correctly handling pre-releases, dev-releases, and post-releases.
- Import-time verification prevents subtle downstream failures by ensuring clear, actionable failure diagnostics before any provider operations run.
- Extracting base version strings eliminates false incompatibility triggers resulting from development or release candidate suffixes on host framework installations.

## Consequences

Positive:

- Guarantees deterministic runtime failure with clear diagnostic messages when running on unsupported host framework versions.
- Ensures consistent semantic version comparison behavior across all provider and extension packages.
- Eliminates fragile manual string splitting or regular expression parsing for version validation.

Negative:

- Incurs slight import-time overhead from parsing version strings during package initialization.
- Introduces a mandatory dependency coupling to the packaging library across all provider packages.

## Alternatives

- Manual version string splitting and integer tuple casting (rejected)
  Rejected because: Fails on standard semantic version extensions such as release candidates, dev tags, and post-release identifiers, leading to incorrect compatibility verdicts.
  When valid: Only valid in environments where external dependencies must be strictly zero and version strings adhere strictly to numeric components without suffixes.
- Lazy deferred version checks at provider operator execution time (rejected)
  Rejected because: Defers failure until task execution rather than during package discovery or startup, obscuring root cause and delaying error detection.
  When valid: Valid when provider package imports must remain decoupled from host framework presence, such as isolated tooling or code generation.

## Risks

- Incorrect minimum version constraints could prematurely block functional installations during release transitions.
  Mitigation: Validate compatibility boundaries against repository test matrices spanning minimum and current supported host framework environments.
  Owner: engineering team
- Import-time exceptions prevent package inspection tools from discovering provider metadata.
  Mitigation: Isolate version assertions to runtime entry paths or catch runtime errors during metadata extraction phases.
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
- Centralize version normalization logic within dedicated compatibility modules so that both package entry points and internal features share identical version comparison semantics.
- When raising runtime exceptions upon version mismatch, include the package name, current package version, detected host version, and minimum required version in the error message to streamline debugging.

## Continuation Context

Verify commands:

- Discover the repository test runner from the project manifest and execute the test suite governing provider compatibility and initialization.
- Discover the static analysis and linting configuration from the repository root and verify that all provider packages conform to version checking standards.

Accept when:

- All provider package initialization test cases pass against both compatible and intentionally incompatible mocked host framework environments.
- Static analysis tools report zero violations regarding unauthorized version parsing or manual string splitting across provider modules.

## Enforcement

- Verified by: Automated test suites running across multi-version matrix environments in continuous integration.
- Verified by: Peer review verification ensuring all new provider packages implement packaging.version compatibility checks at module entry points.
- Violation handling: Continuous integration builds fail when version validation tests do not pass or when incompatible host versions do not raise expected runtime errors.
- Violation handling: Pull requests missing standardized version compatibility assertions are blocked during code review.
- Exception process: Exceptions for provider packages requiring alternate compatibility handling must submit an architectural review request documented in the package repository issue tracker.
