---
version: 2
name: fb5aa60d-3bcc-4afc-a28c-b18cf52a0b8a-adoption-of-sphinx-exts-provider-yaml-utils-for-provider-metadata-processing-components-integrating-provider-documentation-utilities-access
description: "Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Components Integrating Provider Documentation Utilities Access"
metadata:
  actual:
    adr_id: fb5aa60d-3bcc-4afc-a28c-b18cf52a0b8a
    status: accepted
    candidate_group_id: fa3a3547-901f-4021-b7e2-85d5d74dd8b1
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Components Integrating Provider Documentation Utilities Access

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `providers-summary-docs`

Applies to:
- `**` (whole root)

## Context

- Documentation generation processes require standardized extraction of metadata from provider configuration definitions.
- Evidence indicates usage of internal module sphinx_exts.provider_yaml_utils to handle provider configuration data alongside documentation constants.
- The pattern is currently observed in an isolated single-module scope, limiting confirmation of repository-wide convention.

## Problem Statement

Documentation build processes that consume structured provider configurations risk divergent parsing logic and maintenance overhead when metadata extraction is duplicated across documentation components.

## Decision

- **R-FB5AA60D-001** SHOULD: Components integrating provider documentation utilities SHOULD access shared constants via the dedicated documentation constants module rather than hardcoding configuration values.

## Policy Block

In scope:

- Provider documentation generation and configuration modules requiring provider metadata extraction.

Out of scope:

- General documentation sections that do not process provider configuration or metadata.

## Rationale

- Centralizing provider configuration parsing in sphinx_exts.provider_yaml_utils maintains consistent metadata interpretation across documentation builds.
- Reusing internal utility modules reduces duplication and prevents discrepancies in provider feature presentation.
- Evidence substantiates the presence of sphinx_exts.provider_yaml_utils for provider metadata processing in documentation configuration.

## Consequences

Positive:

- Consistent handling of provider metadata across documentation generation tasks.
- Reduced code duplication across documentation components.

Negative:

- Couples documentation configuration directly to the internal interface of the provider YAML utility module.
- Requires documentation maintainers to understand and maintain internal documentation utility modules.

## Alternatives

- Ad-hoc inline parsing of provider metadata within individual documentation configuration modules (rejected)
  Rejected because: Leads to fragmented parsing logic, inconsistent metadata representation, and higher maintenance overhead.
  When valid: Valid only in standalone prototypes with no shared documentation requirements.
- Generic unstructured data parsing without provider-specific schema utilities (rejected)
  Rejected because: Lacks domain-specific validation and transformation logic needed for provider configurations.
  When valid: Valid when processing generic unstructured documents unrelated to provider packages.

## Risks

- Changes to internal schemas in sphinx_exts.provider_yaml_utils may break dependent documentation builds.
  Mitigation: Establish stable module interfaces and validate documentation build output across provider suites.
  Owner: engineering team
- Single-file observation limits architectural certainty and may represent localized rather than project-wide standardization.
  Mitigation: Audit related documentation build components to determine if broader adoption is warranted before enforcing as a mandatory standard.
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
- Import provider metadata utilities from sphinx_exts.provider_yaml_utils when configuring documentation generation.
- Verify that all required environment configuration keys are set prior to executing documentation builds.

## Continuation Context

Verify commands:

- Discover and run the repository documentation build script to verify successful metadata processing.
- Discover and execute the project linter and test suite targeting documentation utility modules.

Accept when:

- The documentation build completes without errors or unhandled metadata parsing exceptions.
- Provider summary documentation accurately reflects the structured data extracted by sphinx_exts.provider_yaml_utils.

## Enforcement

- Verified by: Automated continuous integration documentation build checks.
- Verified by: Code review validation for any documentation configuration changes.
- Violation handling: Pull requests introducing duplicate provider parsing logic will be blocked until unified under the utility module.
- Exception process: Exceptions must be reviewed by the documentation maintainers and justified by unique schema requirements.
