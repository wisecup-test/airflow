---
version: 2
name: b3189061-a51d-4cbe-8ab2-fda4bdb3d006-internal-module-adoption-sphinx-exts-provider-yaml-utils-before-integrating-external-documentation-dependencies-developers
description: "Internal Module Adoption: sphinx_exts.provider_yaml_utils: Before Integrating External Documentation Dependencies Developers"
metadata:
  actual:
    adr_id: b3189061-a51d-4cbe-8ab2-fda4bdb3d006
    status: accepted
    candidate_group_id: 3cf26928-6fc4-4367-ab9b-3651fea71a05
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Internal Module Adoption: sphinx_exts.provider_yaml_utils: Before Integrating External Documentation Dependencies Developers

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers-summary-docs`

Applies to:
- `**` (whole root)

## Context

- Documentation generation for provider packages requires consistent metadata extraction and sidebar navigation structures across build workflows.
- Internal utility modules provide centralized helpers for loading provider package metadata and maintaining uniform documentation constants.
- Automated API documentation pipelines generate verbose mapper notices that necessitate selective log filtering during documentation generation.

## Problem Statement

Documentation generation workflows require dynamic provider package metadata and navigation structures without duplicating extraction logic or cluttering build logs with repetitive mapper notices.

## Decision

- **R-B3189061-001** MUST: Before integrating external documentation dependencies, developers MUST discover the repository dependency manifest and authoritative lock artifact to verify the exact resolved version.

## Policy Block

In scope:

- Documentation configuration modules requiring provider metadata resolution and build context initialization.

Out of scope:

- Application core runtime modules and standalone client libraries outside the documentation build pipeline.

## Rationale

- Centralizing provider metadata retrieval in sphinx_exts.provider_yaml_utils ensures uniform documentation schemas across provider modules.
- Attaching log filters to autoapi logger instances prevents noisy diagnostic entries from obscuring genuine documentation build warnings.
- Deriving package identifiers and build flags from runtime environment variables allows identical configuration modules to support diverse package targets.

## Consequences

Positive:

- Standardizes provider documentation layout and navigation context across provider packages.
- Eliminates duplicate metadata extraction logic by consolidating helper utilities into dedicated internal modules.
- Maintains clean build logs by systematically filtering routine autoapi diagnostic records.

Negative:

- Introduces coupling between documentation configuration modules and internal helper utilities.
- Requires documentation build pipelines to supply expected environment variables prior to execution.

## Alternatives

- Inline YAML parsing within individual documentation configuration files (rejected)
  Rejected because: Inlining YAML parsing duplicates extraction logic across configuration modules and increases maintenance overhead.
  When valid: Valid only in isolated documentation builds with no shared provider metadata requirements.
- Unfiltered logging output during automated API documentation generation (rejected)
  Rejected because: Unfiltered logging allows repetitive mapper notices to obscure actionable build failures.
  When valid: Valid when debugging AutoAPI mapper internals during active tool development.

## Risks

- Changes to internal helper module interfaces could break documentation build execution.
  Mitigation: Verify documentation build pipelines in continuous integration before releasing updates to helper modules.
  Owner: Documentation engineering team
- Missing runtime environment variables may cause documentation generation to fail or produce incomplete contexts.
  Mitigation: Validate environment variables with appropriate fallback handling or explicit configuration validation checks.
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
- Discover the project repository build definition to identify the designated documentation build workflow.
- Verify that the internal utility module is accessible on the module search path before invoking documentation generation.

## Continuation Context

Verify commands:

- Discover the repository task automation definition and execute the configured documentation build target.
- Inspect the project testing script definitions and run the test suite covering documentation utilities.

Accept when:

- The documentation build target completes successfully without errors.
- Provider navigation contexts and metadata are properly populated in the generated documentation output.
- Log outputs remain free of suppressed autoapi mapper warnings.

## Enforcement

- Verified by: Automated continuous integration documentation build checks.
- Verified by: Peer code review for changes to documentation configurations and helper utilities.
- Violation handling: Pull requests introducing hardcoded metadata or duplicate extraction logic will be rejected during review.
- Violation handling: Build pipeline failures caused by missing environment variables or broken helper imports block merges.
- Exception process: Exceptions must be submitted via architectural issue ticket and approved by the documentation maintainers.
