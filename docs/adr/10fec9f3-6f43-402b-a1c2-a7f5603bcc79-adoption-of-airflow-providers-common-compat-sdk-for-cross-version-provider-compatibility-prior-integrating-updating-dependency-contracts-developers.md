---
version: 2
name: 10fec9f3-6f43-402b-a1c2-a7f5603bcc79-adoption-of-airflow-providers-common-compat-sdk-for-cross-version-provider-compatibility-prior-integrating-updating-dependency-contracts-developers
description: "Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Prior Integrating Updating Dependency Contracts Developers"
metadata:
  actual:
    adr_id: 10fec9f3-6f43-402b-a1c2-a7f5603bcc79
    status: accepted
    candidate_group_id: b6304bd4-a413-4672-a3a2-bce390997392
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Adoption of airflow.providers.common.compat.sdk for Cross-Version Provider Compatibility: Prior Integrating Updating Dependency Contracts Developers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/kafka`

Applies to:
- `src/airflow/providers/apache/kafka/**`

## Context

- Provider packages frequently interact with optional external integrations that may not be installed in every runtime environment.
- Directly importing optional dependencies at module top level leads to import errors when the optional dependencies are absent.
- Provider packages require a stable compatibility layer to remain functional across multiple framework core releases without breaking changes.
- Adopting a standardized internal compatibility SDK module isolates version drift and provides consistent exception handling across provider components.

## Problem Statement

Provider packages operating in heterogeneous environments face fragmentation when managing cross-version runtime compatibility and optional external integrations. Without a centralized compatibility module, components resort to ad-hoc import error handling or incompatible core interfaces, leading to brittle provider code and poor developer experience when optional capabilities are absent.

## Decision

- **R-10FEC9F3-001** MUST: Prior to integrating or updating dependency contracts, developers MUST inspect the authoritative project resolution lock artifact to verify the exact resolved version and validate that referenced interfaces exist in that version documentation.

## Policy Block

In scope:

- Airflow provider modules implementing hooks, operators, and sensors that declare dependencies on optional provider packages.
- Provider components requiring cross-version compatibility shims and standardized exception contracts.

Out of scope:

- Core framework execution engine internals outside the provider package boundary.
- Third-party client libraries with mandatory, non-optional distribution requirements.

## Rationale

- Standardizing on airflow.providers.common.compat.sdk guarantees consistent optional feature failure handling across hooks and sensors.
- Encapsulating compatibility interfaces in a shared SDK module decouples provider implementations from breaking changes across framework versions.
- Providing clear exception semantics allows calling workflows and user interfaces to distinguish between fatal configuration failures and missing optional dependencies.

## Consequences

Positive:

- Ensures uniform handling of optional provider dependencies with clear, informative failure exceptions.
- Decouples provider packages to maintain compatibility across disparate core framework releases.
- Prevents top-level import failures in runtime environments lacking optional provider packages.

Negative:

- Introduces an additional indirection layer when referencing framework interfaces and exceptions.
- Requires provider packages to maintain dependency alignment with the shared compatibility module.

## Alternatives

- Directly import core framework internals and catch generic ImportError exceptions in each provider (rejected)
  Rejected because: Leads to code duplication, inconsistent user-facing error messages, and maintenance overhead when core framework APIs change across versions.
  When valid: In single-package standalone applications without cross-version distribution requirements.
- Make all optional integrations mandatory package dependencies (rejected)
  Rejected because: Bloats installation footprints and forces downstream consumers to install heavy dependencies that may never be utilized in their environment.
  When valid: When a provider has an absolute, unavoidable requirement for an external library to perform any operation.

## Risks

- Breaking changes in the compatibility SDK itself could impact multiple provider packages simultaneously.
  Mitigation: Enforce strict semantic versioning and regression test coverage within the compatibility SDK test suite.
  Owner: engineering team
- Developers might inadvertently bypass the compatibility module and import from deprecated framework paths.
  Mitigation: Implement automated static analysis rules in code review pipelines to prevent direct imports of deprecated internals.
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
- When implementing deferred imports for optional integrations, place the import statement inside the execution or configuration method where the external capability is first required.
- Ensure that when raising compatibility exceptions, the error message provides explicit guidance on the missing dependency requirements needed to enable the feature.

## Continuation Context

Verify commands:

- Discover the project test runner configuration and execute the test suite covering provider hooks and sensors to verify compatibility error paths.
- Discover the project static analysis configuration and run code verification checks across provider packages to ensure no direct deprecated core imports exist.

Accept when:

- All provider hook and sensor tests pass, including test cases validating that optional dependency imports raise AirflowOptionalProviderFeatureException when absent.
- Static analysis checks pass without flagging any forbidden direct imports of framework-internal compatibility utilities.

## Enforcement

- Verified by: Automated continuous integration pipelines executing test suites and static analysis rules.
- Verified by: Peer code review verifying that all optional dependency imports adhere to the compatibility SDK pattern.
- Violation handling: Continuous integration failures blocking pull request merges when forbidden direct imports or improper exception handling are detected.
- Violation handling: Review rejection requiring refactoring to adopt the shared compatibility SDK interfaces.
- Exception process: Proposed exceptions must be submitted with architectural rationale and approved by the core provider maintainers.
