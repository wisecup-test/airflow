---
version: 2
name: f563741c-02ce-4f61-9d35-eab5fbbe6fec-adoption-of-sphinx-autoapi-and-sphinx-jinja-documentation-extension-protocols-before-implementing-updating-documentation-generation-dependencies
description: "Adoption of sphinx.autoapi and sphinx_jinja Documentation Extension Protocols: Before Implementing Updating Documentation Generation Dependencies"
metadata:
  actual:
    adr_id: f563741c-02ce-4f61-9d35-eab5fbbe6fec
    status: accepted
    candidate_group_id: 1d407691-0e18-481b-962c-2737dc0d7044
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx.autoapi and sphinx_jinja Documentation Extension Protocols: Before Implementing Updating Documentation Generation Dependencies

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers-summary-docs`

Applies to:
- `**` (whole root)

## Context

- Public API reference documentation generation requires dynamic extension loading to process provider packages and reference documentation.
- Automated API mappers emit diagnostic log records that require systematic filtering to avoid cluttering documentation generation logs.
- Documentation context and sidebar layouts require unified programmatic registration derived from package metadata and environment configuration.

## Problem Statement

Generating external and public API documentation across disparate provider packages requires consistent extension configuration and automated API mapping without emitting noisy, benign diagnostic warnings that obscure documentation build issues.

## Decision

- **R-F563741C-001** MUST: Before implementing or updating documentation generation dependencies, developers MUST discover the dependency manifest and authoritative resolution artifact to verify the exact locked version.

## Policy Block

In scope:

- Documentation configuration modules generating public and external API package references.
- Subsystems managing automated API mapping and custom documentation template rendering.

Out of scope:

- Core runtime application code and non-documentation modules.
- Internal utility packages that do not participate in public API document generation.

## Rationale

- Extending documentation plugins dynamically via extensions.extend ensures modular inclusion of template rendering and provider reference builders without altering core documentation engine defaults.
- Attaching filter callbacks to the sphinx.autoapi.mappers.base logger silences known false-positive mapper diagnostics while preserving critical documentation generation errors.
- Extracting sidebar and HTML context generation into dedicated functions centralizes presentation metadata management across documentation targets.

## Consequences

Positive:

- Enables structured generation of external API reference documentation across provider packages.
- Prevents build output noise by filtering non-actionable automated API mapping messages.
- Maintains decoupled configuration helpers for sidebar navigation and HTML context generation.

Negative:

- Couples documentation configuration to internal logging structures of the automated API mapper.
- Increases configuration surface area through dynamic extension registration and context injection.

## Alternatives

- Rely solely on static configuration without programmatic extension or context hooks (rejected)
  Rejected because: Static declarations cannot dynamically evaluate package configuration or register programmatic log filters for automated API mapping.
  When valid: Valid when documentation structure is uniform and does not require custom template processing or log suppression.
- Suppress all documentation build logging output indiscriminately (rejected)
  Rejected because: Global suppression hides genuine documentation syntax errors and broken reference links.
  When valid: Valid only in non-interactive environments where documentation logs are not analyzed for failures.

## Risks

- Upstream changes in the automated API mapping logger hierarchy may invalidate the sphinx.autoapi.mappers.base filter hook.
  Mitigation: Verify logger name contracts during dependency updates and validate log output during documentation generation.
  Owner: Documentation engineering team
- Custom extension loading may fail if referenced extension packages are absent from the resolved environment.
  Mitigation: Enforce dependency synchronization through authoritative resolution artifacts prior to documentation execution.
  Owner: Documentation engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that all custom documentation extensions are declared in the project dependency manifest before invoking extensions.extend.
- Implement log filter functions to evaluate log records specifically from sphinx.autoapi.mappers.base to avoid suppressing records from other documentation subsystems.

## Continuation Context

Verify commands:

- Discover the project documentation build script from repository configuration files and execute the build to verify extension loading.
- Discover the project static analysis and linting execution scripts to verify documentation configuration syntax and filter functions.

Accept when:

- Documentation generation completes successfully with zero unhandled extension errors.
- Automated API mapping logs are free from filtered benign diagnostic noise while surfacing genuine documentation errors.

## Enforcement

- Verified by: Automated continuous integration documentation build workflows.
- Verified by: Peer code review for changes to documentation configuration modules.
- Violation handling: Pull requests causing documentation build failures or unmanaged log noise are blocked until resolved.
- Exception process: Exceptions for temporary logging bypasses require written justification and approval from documentation maintainers.
