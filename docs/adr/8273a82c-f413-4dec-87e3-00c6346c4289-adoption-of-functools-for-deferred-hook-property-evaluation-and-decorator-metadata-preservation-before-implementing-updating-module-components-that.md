---
version: 2
name: 8273a82c-f413-4dec-87e3-00c6346c4289-adoption-of-functools-for-deferred-hook-property-evaluation-and-decorator-metadata-preservation-before-implementing-updating-module-components-that
description: "Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Before Implementing Updating Module Components That"
metadata:
  actual:
    adr_id: 8273a82c-f413-4dec-87e3-00c6346c4289
    status: accepted
    candidate_group_id: 7a366cfe-7031-424a-9914-2ff5d3e3dd80
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Before Implementing Updating Module Components That

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers/alibaba`

Applies to:
- `src/airflow/providers/alibaba/cloud/**`

## Context

- Cloud provider extensions in the workflow engine require interaction with remote cloud services through client hooks.
- Initializing cloud client hooks during operator or sensor instantiation forces network connections and credential resolution during task parsing phases rather than task execution phases.
- Repetitive instantiation of client hooks across execution, polling loops, and termination handlers causes connection overhead and redundant network requests.
- Custom method decorators that wrap provider hook actions risk stripping callable signatures, parameter metadata, and docstrings necessary for framework introspection.

## Problem Statement

Provider operators, sensors, and log handlers need a standardized, lazy mechanism to instantiate and reuse external service hooks only when accessed during task execution. Eager instantiation in class constructors leads to premature authentication calls during workflow parsing, while manual attribute-caching logic creates boilerplate and inconsistent lifecycle management. Furthermore, method decorators wrapping hook operations must preserve introspection metadata to ensure compatibility with runtime parameter binding.

## Decision

- **R-8273A82C-001** MUST: Before implementing or updating module components that rely on runtime libraries, the consumer MUST inspect the project dependency manifest and resolved lock artifact to confirm the active environment specification without assuming unverified version capabilities.

## Policy Block

In scope:

- Airflow provider operator and sensor implementations managing remote cloud connections.
- Remote log handlers requiring lazy connection initialization and bucket configuration parsing.
- Provider hook decorators providing parameter default fallbacks and signature binding.

Out of scope:

- Pure utility functions and stateless helper classes that do not manage external network connections.
- Components where connection instances must be recreated on every call due to changing credentials.

## Rationale

- Using functools cached_property delays client creation until the hook attribute is actually referenced at runtime, eliminating connection attempts during parsing and workflow scheduling.
- Memoizing the hook instance on the object ensures that tight polling loops in sensors and execution monitors reuse the existing connection rather than opening multiple network sockets.
- Standardizing on functools wraps across hook parameter decorators guarantees that runtime introspection and signature binding continue to work correctly across wrapped methods.
- Adopting standard library capabilities avoids unnecessary external dependencies and provides uniform, predictable hook access across all cloud provider modules.

## Consequences

Positive:

- Eliminates premature connection creation and credential parsing during workflow scheduling cycles.
- Guarantees a single hook instance per operator or sensor execution lifecycle, reducing socket churn and connection setup latency.
- Preserves callable signatures and docstrings across hook method wrappers, ensuring transparent parameter introspection.
- Standardizes hook access conventions across diverse provider components, simplifying maintenance.

Negative:

- Cached hook instances persist for the lifetime of the operator or sensor instance, preventing dynamic credential rotation without explicit property re-evaluation.
- Mutating underlying connection attributes after initial hook property evaluation has no effect unless the cached attribute is explicitly deleted.

## Alternatives

- Eager hook instantiation in constructor (rejected)
  Rejected because: Instantiating hooks in constructor methods initiates network or credential resolution during workflow parsing on the scheduler, causing performance degradation and potential credential lookup failures.
  When valid: Valid only in standalone command-line scripts where instantiation immediately precedes single-shot execution.
- Manual private attribute caching via custom boilerplate (rejected)
  Rejected because: Manually checking for a private backing attribute before creating an instance introduces repetitive boilerplate, is error-prone, and lacks consistent thread safety semantics.
  When valid: Valid in environments lacking property memoization support in the standard runtime.
- Re-instantiating hook instances on every method invocation (rejected)
  Rejected because: Creates significant network overhead and latency during high-frequency polling operations in sensor poke methods and execution monitors.
  When valid: Valid when external service connections must never be pooled or reused across successive requests.

## Risks

- Stale connection state if long-running polling operations exceed authentication token lifetimes
  Mitigation: Design hook implementations to manage token refreshing internally beneath the cached hook interface
  Owner: Engineering Team
- Thread safety issues if an operator instance is shared across concurrent execution threads
  Mitigation: Enforce thread isolation per task instance execution context so operator instances remain single-threaded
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
- When defining operators and sensors, declare the hook property with cached_property and provide return type annotations matching the concrete hook class.
- When migrating legacy components containing get_hook methods, decorate the method with a property and deprecation warning while delegating internally to the cached hook property.
- Ensure any custom decorator defined within provider hooks uses functools wraps on the inner wrapper to preserve function metadata.

## Continuation Context

Verify commands:

- test_runner="$(find . -maxdepth 3 -type f -executable -name "*test*" | head -n 1)"; [ -n "${test_runner}" ] && "${test_runner}"
- lint_runner="$(find . -maxdepth 3 -type f -executable -name "*lint*" | head -n 1)"; [ -n "${lint_runner}" ] && "${lint_runner}"
- type_checker="$(find . -maxdepth 3 -type f -executable -name "*check*" | head -n 1)"; [ -n "${type_checker}" ] && "${type_checker}"

Accept when:

- All unit tests for provider operators, sensors, hooks, and logging handlers pass successfully via the project test runner.
- Static analysis confirms hook properties in provider operators and sensors use cached_property without eager constructor instantiation.
- All hook-level decorators retain original callable signatures and pass type checking.

## Enforcement

- Verified by: Continuous integration static analysis rules checking for unauthorized eager client instantiation in constructors.
- Verified by: Pull request code reviews verifying appropriate use of cached_property and functools wraps.
- Violation handling: Pull requests introducing eager connection calls in constructors or manual caching boilerplate will be rejected during automated checks and review.
- Exception process: Architectural exceptions require approval from provider module maintainers with documented justification explaining why deferred caching is unsuitable.
