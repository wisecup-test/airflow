---
version: 2
name: f097818e-285d-4fee-8239-76c62a142f37-direct-os-environ-access-in-docs-provider-conf-before-implementing-dependencies-supporting-configuration-resolution
description: "Direct os.environ Access in docs.provider_conf: Before Implementing Dependencies Supporting Configuration Resolution"
metadata:
  actual:
    adr_id: f097818e-285d-4fee-8239-76c62a142f37
    status: accepted
    candidate_group_id: 78cd0891-47bd-431d-a1df-af7df5170866
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Direct os.environ Access in docs.provider_conf: Before Implementing Dependencies Supporting Configuration Resolution

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/apache/drill`

Applies to:
- `docs/**`

## Context

- Documentation generation processes require package identity metadata provided at build execution time.
- The codebase reads configuration directly from the execution environment using standard os.environ mapping.
- The pattern is isolated to documentation configuration rather than application runtime or secrets management infrastructure.

## Problem Statement

Documentation configurations requiring external package identifiers rely on runtime environment variables, requiring explicit boundaries between general configuration parameters and sensitive secrets.

## Decision

- **R-F097818E-001** MUST: Before implementing dependencies supporting configuration resolution, the consumer MUST inspect the repository lock artifact and verify the exact resolved version.

## Policy Block

In scope:

- Documentation configuration modules requiring environment-supplied package metadata.

Out of scope:

- Application runtime business logic and production secrets management workflows.

## Rationale

- Static analysis observed a single instance of os.environ index access within documentation configuration.
- Using environment variables for package naming separates documentation build identity from static source definitions.
- Direct indexing of os.environ without fallback handling indicates a build-time assumption that execution context is strictly managed.

## Consequences

Positive:

- Enables dynamic parameterization of documentation builds based on execution environment context.
- Maintains lightweight configuration logic without introducing third-party configuration dependencies.

Negative:

- Direct dictionary indexing raises unhandled key exceptions if expected environment variables are absent during execution.
- Risks conflating generic runtime environment parameters with sensitive credentials if unmanaged environment reading expands beyond documentation contexts.

## Alternatives

- Dedicated external configuration management library adoption (rejected)
  Rejected because: Introducing an external dependency for retrieving a single build metadata identifier in documentation configuration introduces unnecessary complexity.
  When valid: When application runtime components require multi-layered hierarchical configuration schemas and dynamic credential rotation.
- Static hardcoding of package metadata in configuration files (rejected)
  Rejected because: Prevents dynamic package naming across multi-provider build pipelines without modifying source configuration files.
  When valid: When configuration values remain immutable across all build environments and distribution packages.

## Risks

- Build failure due to missing environment keys during documentation compilation.
  Mitigation: Ensure continuous integration environments populate required variables prior to build execution.
  Owner: engineering team
- Accidental exposure of sensitive variables if environment dumping is enabled in documentation logging.
  Mitigation: Restrict environment variable access strictly to declared non-sensitive build keys.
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
- Ensure documentation configuration reads environment variables only for build identification and does not export or print environment dictionaries to artifacts.

## Continuation Context

Verify commands:

- Discover the repository build script and run the documentation build pipeline to verify configuration variables are properly resolved.
- Discover and run the project static analysis suite to verify no sensitive credentials are read directly via environment variable indexing.

Accept when:

- The documentation build completes successfully when the declared environment variable is supplied.
- Static analysis checks confirm no sensitive credentials or authentication secrets are retrieved via direct environment mapping.

## Enforcement

- Verified by: Continuous integration verification running build and documentation checks.
- Verified by: Static analysis security linters scanning for credential exposure patterns.
- Verified by: Peer review on pull requests touching configuration files.
- Violation handling: Build termination upon unhandled key errors during build execution.
- Violation handling: Pull request rejection if unmanaged environment access is detected outside documented configuration scopes.
- Exception process: Submit an architectural review request to the engineering team documenting why direct environment variable indexing is required over standardized configuration interfaces.
