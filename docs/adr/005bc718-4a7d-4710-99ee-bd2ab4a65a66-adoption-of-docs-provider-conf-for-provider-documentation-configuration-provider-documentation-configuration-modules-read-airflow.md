---
version: 2
name: 005bc718-4a7d-4710-99ee-bd2ab4a65a66-adoption-of-docs-provider-conf-for-provider-documentation-configuration-provider-documentation-configuration-modules-read-airflow
description: "Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Configuration Modules Read Airflow"
metadata:
  actual:
    adr_id: 005bc718-4a7d-4710-99ee-bd2ab4a65a66
    status: accepted
    candidate_group_id: f2aa9c2d-a93b-4a8a-ac42-5979c9a01b5e
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Configuration Modules Read Airflow

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `docs/**`

## Context

- Provider documentation configurations require uniform theming, extension loading, and metadata inheritance.
- The docs.provider_conf module provides shared configuration defaults across provider packages.
- Dynamic package identity is established at documentation generation time by reading AIRFLOW_PACKAGE_NAME from os.environ.

## Problem Statement

Provider packages require consistent documentation build settings and dynamic package identification, but duplicating configuration logic across individual provider directories introduces drift and maintenance overhead.

## Decision

- **R-005BC718-001** SHOULD: Provider documentation configuration modules SHOULD read AIRFLOW_PACKAGE_NAME from os.environ to dynamically resolve provider identity rather than hardcoding static package names.

## Policy Block

In scope:

- Documentation configuration files across provider packages that inherit shared documentation defaults.

Out of scope:

- Core application runtime code and standalone utility packages that do not generate provider documentation.

## Rationale

- Centralizing documentation configuration in docs.provider_conf avoids duplicating shared documentation logic across provider packages.
- Reading AIRFLOW_PACKAGE_NAME dynamically via os.environ allows documentation builds to resolve provider package identities without hardcoded references.

## Consequences

Positive:

- Ensures consistent documentation settings and formatting across provider modules.
- Decouples documentation logic from hardcoded package names by reading configuration at runtime.

Negative:

- Build failures occur if the required environment variable is not defined in the build environment.
- Creates a tight dependency on the internal shared documentation configuration module.

## Alternatives

- Duplicate static configuration values across individual provider documentation files (rejected)
  Rejected because: Causes configuration drift and increases maintenance overhead across provider sub-packages
  When valid: Valid only for isolated packages that do not participate in shared documentation structures
- Pass provider package metadata exclusively through CLI arguments rather than environment variables (rejected)
  Rejected because: Complicates build tool integration across diverse continuous integration pipelines
  When valid: Valid when environment variable access is strictly restricted by security sandboxing

## Risks

- Missing AIRFLOW_PACKAGE_NAME environment variable causes documentation build failure
  Mitigation: Provide meaningful error messaging when AIRFLOW_PACKAGE_NAME is missing from the environment during documentation execution.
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
- Import docs.provider_conf at the entrypoint of the provider documentation configuration before declaring provider-specific settings.
- Ensure the execution environment exports AIRFLOW_PACKAGE_NAME before invoking the documentation build suite.

## Continuation Context

Verify commands:

- Discover and execute the repository documentation build verification command to ensure documentation configuration imports resolve correctly.
- Discover and run the repository static analysis command to verify adherence to shared documentation module standards.

Accept when:

- Documentation build completes successfully without configuration resolution errors.
- Provider package metadata correctly reflects the ambient environment variable during documentation compilation.

## Enforcement

- Verified by: Automated documentation build validation in continuous integration workflows.
- Verified by: Peer review for changes touching provider documentation configurations.
- Violation handling: Continuous integration build failure blocking merge until documentation configuration complies with the shared module pattern.
- Exception process: Submit an architecture exception request to the documentation and build infrastructure maintainers.
