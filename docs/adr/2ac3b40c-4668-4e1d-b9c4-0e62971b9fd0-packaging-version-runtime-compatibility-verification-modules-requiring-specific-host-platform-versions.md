---
version: 2
name: 2ac3b40c-4668-4e1d-b9c4-0e62971b9fd0-packaging-version-runtime-compatibility-verification-modules-requiring-specific-host-platform-versions
description: "packaging.version Runtime Compatibility Verification: Modules Requiring Specific Host Platform Versions"
metadata:
  actual:
    adr_id: 2ac3b40c-4668-4e1d-b9c4-0e62971b9fd0
    status: accepted
    candidate_group_id: 7920c189-12b0-4da1-a384-d35dc195d1d1
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/**
---

# packaging.version Runtime Compatibility Verification: Modules Requiring Specific Host Platform Versions

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hive`

Applies to:
- `src/airflow/providers/apache/hive/**`

## Context

- Provider packages rely on capabilities introduced in specific revisions of the host platform and must prevent execution when requirements are not satisfied.
- String comparisons and loose numeric checks fail to handle complex release identifiers, prereleases, and post-releases reliably.
- Explicit initialization checks guard against subtle runtime errors by validating host platform versions prior to loading dependent provider components.

## Problem Statement

Provider packages require host framework capabilities that are only present in specific revisions. Without standardized version parsing and early boundary checks, incompatible environments fail deep within operational execution rather than failing fast at module load time.

## Decision

- **R-2AC3B40C-001** MUST: Modules requiring specific host platform versions MUST validate environment compatibility using packaging.version.parse or packaging.version.Version before initializing provider components.

## Policy Block

In scope:

- Provider packages and integration modules requiring minimum host platform version prerequisites.
- Compatibility helper modules responsible for abstracting platform contract differences.

Out of scope:

- Standalone packages that have no host platform dependencies or version prerequisites.
- Internal utility routines where host environment versions have already been verified at package boundary.

## Rationale

- Standardized parsing via packaging.version provides robust semantic version comparison that accounts for base versions, release candidates, and local version tags.
- Failing fast at package initialization prevents partially loaded modules and corrupted state during pipeline orchestration.
- Centralizing version detection contracts avoids fragmented and inconsistent check routines across provider implementations.

## Consequences

Positive:

- Guarantees immediate failure at initialization time if host platform prerequisites are not satisfied.
- Ensures accurate semantic version parsing and canonical comparison across version schemes.
- Isolates compatibility logic into dedicated boundaries rather than scattering ad-hoc checks.

Negative:

- Introduces an explicit runtime dependency on the version parsing library.
- Adds a small latency cost during package initialization to execute version parsing and comparisons.

## Alternatives

- String-based or tuple-based manual version comparison (rejected)
  Rejected because: Prone to formatting anomalies, semantic versioning edge cases, and post-release suffix discrepancies.
  When valid: Only when external parsing libraries cannot be imported and version formats are guaranteed strictly numeric.
- Relying exclusively on package distribution metadata without runtime assertions (rejected)
  Rejected because: Allows execution to proceed in environments where dependency resolution was bypassed or satisfied with unsupported host installations, leading to delayed failures.
  When valid: When execution environments strictly guarantee dependency compliance prior to invocation.

## Risks

- Unexpected version string formats from non-standard or development host builds causing unhandled parsing exceptions.
  Mitigation: Normalize version representations to canonical base strings prior to parsing and comparison.
  Owner: Engineering Team
- Performance overhead during package discovery and initialization when checking versions.
  Mitigation: Ensure version verification routines only perform lightweight parsing without triggering heavy sub-dependency imports.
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
- Centralize version extraction and base normalization routines within designated compatibility modules to prevent redundant parsing.
- Invoke compatibility assertions immediately within top-level package initialization before importing subsystem submodules.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting scripts to verify compliance with compatibility verification rules.
- Discover and run the project test execution runner targeting package initialization and version compatibility test suites.

Accept when:

- Module initialization completes cleanly when running against a supported host environment.
- Module initialization raises a runtime exception when the parsed host version is below the declared threshold.
- Project test suites for compatibility and package initialization pass without regression.

## Enforcement

- Verified by: Automated continuous integration test suites executing initialization tests under supported and unsupported simulated environments.
- Verified by: Automated static analysis checks verifying compliance with compatibility verification rules across provider initialization modules.
- Verified by: Peer review on pull requests touching package initialization and compatibility modules.
- Violation handling: Pull requests introducing unparsed or unverified host platform interactions will fail CI verification.
- Violation handling: Unauthorized bypass of initialization guards blocks release packaging and distribution.
- Exception process: Exceptions must be submitted via architectural review with documented justification for bypassing initialization version guards.
- Exception process: Temporary exemptions must specify an expiration milestone or release cycle.
