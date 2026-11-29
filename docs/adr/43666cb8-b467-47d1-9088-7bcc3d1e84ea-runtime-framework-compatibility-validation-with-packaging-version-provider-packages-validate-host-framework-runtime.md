---
version: 2
name: 43666cb8-b467-47d1-9088-7bcc3d1e84ea-runtime-framework-compatibility-validation-with-packaging-version-provider-packages-validate-host-framework-runtime
description: "Runtime Framework Compatibility Validation with packaging.version: Provider Packages Validate Host Framework Runtime"
metadata:
  actual:
    adr_id: 43666cb8-b467-47d1-9088-7bcc3d1e84ea
    status: accepted
    candidate_group_id: e1d41e17-407c-4482-b29e-4780ef85e30b
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# Runtime Framework Compatibility Validation with packaging.version: Provider Packages Validate Host Framework Runtime

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/hdfs`

Applies to:
- `src/airflow/providers/apache/hdfs/**`

## Context

- Extension provider packages depend on specific core framework runtime capabilities, contracts, and internal interfaces that vary across framework releases.
- Running provider packages against incompatible host framework versions causes unpredictable failures during task execution rather than at startup.
- Standardizing runtime version parsing and comparison enables early detection and fail-fast validation during package initialization.

## Problem Statement

Provider packages extending a host framework require a deterministic, fail-fast mechanism to verify that the active runtime environment satisfies declared baseline compatibility requirements without relying on implicit failure modes.

## Decision

- **R-43666CB8-001** MUST: Provider packages MUST validate host framework runtime compatibility at initialization by parsing framework version strings with packaging.version and halting execution with a RuntimeError if the active version does not satisfy the declared minimum baseline.

## Policy Block

In scope:

- Provider packages and integration modules that depend on host framework runtime capabilities.
- Package initialization routines establishing compatibility boundaries with host framework environments.

Out of scope:

- Standalone utility modules that operate independently of host framework runtime versions.
- Build-time dependency resolution performed outside runtime application initialization.

## Rationale

- Direct string comparisons fail on semantic versioning structures such as multi-digit minor versions, patch releases, and developmental suffixes.
- Validating compatibility at package initialization via packaging.version guarantees fail-fast behavior with explicit diagnostic error messages before invalid states occur.
- Extracting the base_version attribute ensures stable evaluation against patched or local framework installations while enforcing required feature boundaries.

## Consequences

Positive:

- Prevents downstream runtime failures by validating host framework compatibility deterministically at package import.
- Ensures mathematically correct semantic version comparison across complex release identifiers and metadata tags.
- Provides clear diagnostic error messaging when an incompatible host framework environment is detected.

Negative:

- Adds an import-time dependency on semantic version parsing routines during package initialization.
- Introduces slight initialization overhead to parse and evaluate host framework version strings upon initial import.

## Alternatives

- Rely exclusively on package installation metadata constraints without runtime checks (rejected)
  Rejected because: Environment drift and non-isolated installation environments allow incompatible host runtimes to load provider packages, causing unpredictable failures during execution.
  When valid: Valid when deployment runtimes guarantee strict, immutable isolation between host frameworks and extension modules.
- Custom string splitting and numeric tuple comparisons for version validation (rejected)
  Rejected because: Custom string parsing fails to normalize complex semantic release formats including pre-releases, developmental tags, and local version identifiers.
  When valid: Valid in constrained runtime environments where third-party packaging libraries cannot be introduced.

## Risks

- Non-standard version suffixes or local build metadata on the host framework could trigger false positive compatibility rejections.
  Mitigation: Normalize parsed version representations by evaluating the base_version attribute prior to minimum requirement validation.
  Owner: engineering team
- Redundant version parsing across multiple entrypoints could introduce avoidable initialization overhead.
  Mitigation: Execute compatibility validation once during package initialization and cache parsed version objects within a dedicated compatibility module.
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
- Encapsulate host framework version extraction and parsing routines within centralized compatibility helper modules to ensure uniform validation across provider entrypoints.
- Construct descriptive error messages within raised runtime exceptions detailing both the active host framework version and the minimum requirement.

## Continuation Context

Verify commands:

- Discover the project test runner and execute the automated test suite verifying compatibility boundary enforcement.
- Discover the static analysis and linting scripts to verify adherence to version parsing import conventions.

Accept when:

- Runtime compatibility verification raises the designated runtime error when executed against unsupported host framework versions.
- Package initialization succeeds without warning or error when the host framework satisfies the required baseline version.
- Automated test suites covering version compatibility modules execute and pass.

## Enforcement

- Verified by: Automated compatibility test suites validating package initialization against supported and unsupported host framework versions.
- Verified by: Peer code review confirming that new provider integrations invoke standard version verification routines at module boundaries.
- Violation handling: Pull requests introducing provider entrypoints without compatibility validation are rejected during code review.
- Violation handling: Incompatible runtime environments encounter immediate termination with descriptive error notifications upon package import.
- Exception process: Exceptions require documented architectural justification and explicit sign-off from module maintainers confirming cross-version compatibility without verification checks.
