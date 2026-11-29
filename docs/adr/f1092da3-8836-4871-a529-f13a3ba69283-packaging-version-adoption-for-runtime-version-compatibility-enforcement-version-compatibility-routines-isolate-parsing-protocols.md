---
version: 2
name: f1092da3-8836-4871-a529-f13a3ba69283-packaging-version-adoption-for-runtime-version-compatibility-enforcement-version-compatibility-routines-isolate-parsing-protocols
description: "packaging.version Adoption for Runtime Version Compatibility Enforcement: Version Compatibility Routines Isolate Parsing Protocols"
metadata:
  actual:
    adr_id: f1092da3-8836-4871-a529-f13a3ba69283
    status: accepted
    candidate_group_id: e7564560-58b6-4bf2-986b-bfe867cbbe31
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - src/airflow/providers/apache/livy/**
---

# packaging.version Adoption for Runtime Version Compatibility Enforcement: Version Compatibility Routines Isolate Parsing Protocols

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/livy`

Applies to:
- `src/airflow/providers/apache/livy/**`

## Context

- Provider modules run as extensions inside host orchestration environments with evolving public APIs.
- Breaking architectural changes and API deprecations across host versions require provider modules to establish strict minimum baseline compatibility.
- Static dependency specifications alone do not prevent execution when environments have dynamic or shared package resolution.
- Direct string matching or informal version parsing fails to correctly handle semantic version nuances, prereleases, and build metadata.

## Problem Statement

Provider modules require guaranteed minimum API features from the host framework at runtime. Without rigorous semantic version parsing and fail-fast validation during module import, incompatible host environments lead to subtle downstream runtime crashes, undefined symbol errors, or unexpected behavioral divergence during execution.

## Decision

- **R-F1092DA3-001** SHOULD: Version compatibility routines SHOULD isolate version parsing protocols within dedicated compatibility helpers such as get_base_airflow_version_tuple rather than distributing inline version comparisons across functional components.

## Policy Block

In scope:

- Provider packages and integration modules that interface with the host framework runtime.
- Package initialization routines and version compatibility adapter modules.

Out of scope:

- Core business logic internal to operators or hooks that do not depend on host version variations.
- Standalone utilities that operate independently of host framework APIs.

## Rationale

- Observed invocations of packaging.version.parse and packaging.version.Version demonstrate a standardized strategy for parsing version identifiers conforming to standard version specifications.
- Normalizing version identifiers through base_version eliminates false mismatches caused by developmental releases, suffixes, or build metadata.
- Import-time verification via RuntimeError provides immediate fail-fast feedback, preventing partial execution under unsupported runtime configurations.

## Consequences

Positive:

- Standardized, reliable semantic version parsing compliant with standard packaging specifications.
- Fail-fast error reporting during import prevents obscure runtime failures downstream.
- Centralized version abstraction simplifies updating host minimum requirements across provider modules.

Negative:

- Introduces an explicit import-time dependency on the packaging library within the provider module boundary.
- Module initialization fails immediately when running against older host framework installations, precluding degraded fallback execution unless explicitly caught.

## Alternatives

- Ad-hoc string splitting and integer tuple casting (rejected)
  Rejected because: Fails to reliably handle complex semantic version specifiers, pre-release tags, and local build identifiers
  When valid: Never valid for production provider integrations
- Static dependency constraint enforcement exclusively in package manifests (rejected)
  Rejected because: Cannot defend against pre-installed or decoupled execution environments where dependency ranges are ignored or satisfied via incompatible system packages
  When valid: Acceptable only in strictly containerized single-tenant builds with immutable dependencies

## Risks

- Strict import-time version checks prevent providers from loading in environments where compatible backports or monkey-patches exist
  Mitigation: Centralize version resolution in compatibility modules to permit targeted version overrides where sanctioned
  Owner: engineering team
- Dependency version drift in the packaging library could alter parsing behavior across runtime environments
  Mitigation: Enforce lock artifact resolution and test against all supported environment baselines in automated validation pipelines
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
- Extract version compatibility functions into dedicated helper modules to maintain clean separation between host version detection and provider feature logic.
- Ensure exception messages clearly describe the required host version threshold and the currently detected host version to facilitate rapid operator diagnosis.

## Continuation Context

Verify commands:

- Discover the repository test execution configuration and run the test suite covering provider initialization and version compatibility.
- Execute the repository static analysis and linting targets to verify compliance with version parsing conventions.

Accept when:

- The test suite validates that supported host versions import cleanly and unsupported host versions raise RuntimeError during import.
- Static analysis confirms packaging.version is utilized consistently for all version comparisons across provider modules.

## Enforcement

- Verified by: Automated continuous integration test matrix running provider packages across supported and unsupported host framework versions.
- Verified by: Static analysis linters checking for prohibited raw string splitting or custom version comparison routines.
- Violation handling: Code review rejection for any pull request implementing custom or ad-hoc version comparison logic.
- Violation handling: Automated continuous integration pipeline failures blocking merge if version compatibility checks fail to trigger on out-of-spec host environments.
- Exception process: Proposals to bypass runtime version validation require written architectural justification and sign-off by the framework maintainers.
