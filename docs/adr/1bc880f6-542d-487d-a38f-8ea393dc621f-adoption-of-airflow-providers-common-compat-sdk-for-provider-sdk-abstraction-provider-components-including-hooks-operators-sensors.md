---
version: 2
name: 1bc880f6-542d-487d-a38f-8ea393dc621f-adoption-of-airflow-providers-common-compat-sdk-for-provider-sdk-abstraction-provider-components-including-hooks-operators-sensors
description: "Adoption of airflow.providers.common.compat.sdk for Provider SDK Abstraction: Provider Components Including Hooks Operators Sensors"
metadata:
  actual:
    adr_id: 1bc880f6-542d-487d-a38f-8ea393dc621f
    status: accepted
    candidate_group_id: 7e563d99-485e-4d9d-a416-bbd1b6aa7cf3
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adoption of airflow.providers.common.compat.sdk for Provider SDK Abstraction: Provider Components Including Hooks Operators Sensors

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Provider packages must interact with core execution primitives, operators, hooks, sensors, and UI widgets while running across multiple runtime platform configurations.
- Direct dependency on mutable core package internals exposes provider integrations to breaking API shifts and complicates cross-version support.
- The codebase establishes a unified compatibility module to mediate access to core contracts across provider integration components.

## Problem Statement

Provider components such as hooks, operators, sensors, and link helpers require access to core execution abstractions and runtime context. Directly importing mutable core framework internals causes provider code to break across different platform runtime environments. The system requires a centralized compatibility interface that provides consistent SDK primitives across all provider modules.

## Decision

- **R-1BC880F6-001** MUST: Provider components including hooks, operators, sensors, and links MUST import Airflow SDK execution interfaces and runtime primitives through airflow.providers.common.compat.sdk rather than binding directly to mutable core package internals.

## Policy Block

In scope:

- All provider modules including hooks, operators, sensors, and operator links that consume core execution and runtime contracts.

Out of scope:

- Core framework runtime internals and external third-party service client libraries that operate independently of platform orchestration abstractions.

## Rationale

- Importing runtime abstractions through airflow.providers.common.compat.sdk prevents tight coupling to volatile internal core modules.
- Cross-component usage across hooks, operators, sensors, and links establishes a standard interface boundary for all provider extensions.
- Centralizing compatibility contracts minimizes maintenance surface when platform execution engines evolve.

## Consequences

Positive:

- Provides a stable, uniform abstraction layer for hooks, operators, sensors, and links across varying runtime environments.
- Decouples provider lifecycle and maintenance from internal platform refactorings.
- Centralizes cross-version compatibility logic and eliminates repetitive fallback branching across provider modules.

Negative:

- Introduces an additional abstraction dependency that must be maintained and tracked across releases.
- Requires developers to adhere to compatibility wrapper conventions instead of relying directly on standard framework documentation.

## Alternatives

- Directly import core platform runtime classes and internals without an intermediate compatibility layer (rejected)
  Rejected because: Binds provider components directly to volatile internal platform contracts, requiring breaking updates whenever core APIs change
  When valid: When authoring an internal platform component that strictly tracks a single runtime platform release without backward compatibility requirements
- Implement ad-hoc fallback import routines within each individual provider component (rejected)
  Rejected because: Duplicates branching import logic across disparate modules, introducing high maintenance overhead and divergence risk
  When valid: When isolating a single experimental capability within an isolated prototype module

## Risks

- Compatibility layer lags behind newly introduced platform features or exposes stale abstraction methods.
  Mitigation: Establish automated continuous integration contract tests that validate compatibility interfaces against upstream core runtime releases.
  Owner: Provider Engineering Team
- Developers mistakenly introduce direct imports from legacy core paths, bypassing the compatibility wrapper.
  Mitigation: Configure static analysis import linters to block direct imports of superseded core packages within provider directories.
  Owner: Integration Quality Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- When implementing new operators or extending existing base hooks, import all shared execution context types and operator base contracts through airflow.providers.common.compat.sdk to guarantee compatibility across target execution runtimes.
- Audit all provider connection handling and UI widget definitions to ensure form behaviors and credential resolution align with the interfaces published by the compatibility module.

## Continuation Context

Verify commands:

- Discover and run the repository static analysis and import validation suite to confirm that all provider SDK dependencies resolve through the designated compatibility module.
- Execute the project automated test suite for provider components to validate operator execution, hook authentication, and sensor polling behaviors.
- Run the repository contract verification suite to ensure operator links correctly serialize and persist log view metadata.

Accept when:

- All provider hooks, operators, sensors, and operator links successfully import and execute against the compatibility SDK interface without missing symbol errors.
- Repository verification suites for provider integrations pass completely across the configured execution matrix.
- Static import analysis confirms zero direct imports of superseded core internals within the provider scope.

## Enforcement

- Verified by: Automated continuous integration pipelines running static analysis and import linting rules.
- Verified by: Pull request architectural code reviews validating compliance with provider module standards.
- Violation handling: Pull requests containing unapproved direct imports of core platform internals are blocked from merging until redirected through the compatibility SDK module.
- Exception process: Exceptions require written architectural justification and approval from the provider maintainers documenting why the compatibility module cannot fulfill the contract requirement.
