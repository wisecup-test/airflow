---
version: 2
name: 559f8f85-a518-4e41-a3c9-aae2208861aa-packaging-version-semantic-version-parsing-for-runtime-compatibility-verification-developers-inspect-authoritative-project-dependency-resolution
description: "packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Developers Inspect Authoritative Project Dependency Resolution"
metadata:
  actual:
    adr_id: 559f8f85-a518-4e41-a3c9-aae2208861aa
    status: accepted
    candidate_group_id: 8e6a17f2-8734-4e37-80b3-1249961d95f5
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - src/airflow/providers/apache/drill/**
---

# packaging.version Semantic Version Parsing for Runtime Compatibility Verification: Developers Inspect Authoritative Project Dependency Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `src/airflow/providers/apache/drill/**`

## Context

- Pluggable extension and provider packages often depend on features, interfaces, and lifecycle hooks introduced in specific host framework releases.
- Raw string comparisons and naive tuple parsing fail when encountering post-releases, release candidates, local build identifiers, or developmental versions.
- Incompatible host runtime environments can lead to opaque runtime attribute errors, partial package initialization, and unpredictable operational failures if not intercepted early.
- Adopting packaging.version provides standardized specification compliance for parsing and comparing complex version schemas during package initialization.

## Problem Statement

Pluggable extension modules that integrate with host framework services require a robust mechanism to enforce minimum host capability requirements upon import. Attempting to run extensions against outdated host frameworks causes silent degradation or difficult-to-diagnose runtime exceptions deep in the call stack. Using non-standard parsing mechanisms risks misinterpreting valid semantic versions, making structured version comparison via packaging.version.parse necessary to ensure fail-fast initialization.

## Decision

- **R-559F8F85-001** MUST: Developers MUST inspect the authoritative project dependency resolution artifact to confirm the exact locked version of packaging.version and verify API compatibility before implementing version comparison logic.

## Policy Block

In scope:

- Provider and extension modules requiring host framework compatibility validation during initialization
- Runtime integration boundaries between pluggable libraries and host platform APIs

Out of scope:

- Internal private utility modules with no cross-package host runtime dependencies
- Build-time manifest configuration routines that operate outside runtime module execution

## Rationale

- Standardized parsing using packaging.version.parse correctly interprets structured specification formats including suffixes and metadata, avoiding false negatives during compatibility checks.
- Normalizing through base version extraction guarantees that minor build markers or release candidate suffixes do not invalidate supported framework versions.
- Failing fast during package initialization with a RuntimeError protects consumers from partial initialization state and obscure downstream failures.

## Consequences

Positive:

- Guarantees deterministic, early failure when extension packages are imported into incompatible host framework environments.
- Eliminates version parsing defects associated with non-standard version strings, release candidate markers, and local build metadata.
- Provides explicit, actionable diagnostic notifications for operators diagnosing integration incompatibilities.

Negative:

- Introduces an explicit runtime dependency on packaging.version during package initialization.
- Adds minor execution overhead during initial module import to parse and evaluate version specifications.

## Alternatives

- Ad-hoc string splitting and numeric tuple comparisons (rejected)
  Rejected because: Fails on valid specification qualifiers, development releases, and custom build metadata, leading to fragile compatibility checks
  When valid: Valid only in minimal runtime environments with zero external dependencies and guaranteed uniform numeric versioning schemas
- Declarative packaging metadata enforcement exclusively (rejected)
  Rejected because: Metadata-level dependency declarations are evaluated during package installation but can be bypassed in mutable runtime environments or custom container assemblies
  When valid: Valid when runtime environments are completely immutable and guaranteed to never exhibit dependency drift

## Risks

- Circular imports or latency during package import if packaging.version initialization triggers unintended sub-dependencies.
  Mitigation: Limit imports within the initialization file to isolated packaging.version modules before downstream application imports occur.
  Owner: engineering team
- False rejection of development or patched host framework builds.
  Mitigation: Inspect the base_version property of parsed objects to strip local development tags prior to comparison.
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
- Ensure the minimum required framework version constant is parsed via packaging.version.parse and compared against the parsed base_version property of the active runtime host framework.
- Construct the RuntimeError with an explicit message detailing both the provider package name and the minimum supported host framework version to streamline troubleshooting.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting verification scripts to validate that imports from packaging.version comply with project conventions.
- Discover and run the test suite verification scripts targeting package initialization and compatibility error handling under simulated version environments.

Accept when:

- Module initialization executes cleanly when the host framework version meets or exceeds the required threshold.
- A RuntimeError is raised with an informative diagnostic message when the host framework version falls below the required threshold.

## Enforcement

- Verified by: Automated continuous integration test suites executing across supported matrix runtime environments
- Verified by: Peer code review auditing initialization routines for standardized version comparison logic
- Violation handling: Pull requests introducing ad-hoc string comparisons or unhandled version checks are blocked from merging until aligned with packaging.version standards.
- Exception process: Teams must submit an architectural exception request detailing why runtime host validation cannot be performed via packaging.version before merging custom compatibility logic.
