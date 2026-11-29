---
version: 2
name: cross-cutting-before-writing-code-that-consumes-cf98
description: "Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Before Writing Code That Consumes External"
metadata:
  actual:
    adr_id: cf98bb27-52d8-4afa-9563-ffb3a2508605
    status: accepted
    candidate_group_id: fa3a3547-901f-4021-b7e2-85d5d74dd8b1
    evidence:
      source: deep
  scope:
    root: providers-summary-docs
---

# Adoption of sphinx_exts.provider_yaml_utils for Provider Metadata Processing: Before Writing Code That Consumes External

Scope: applies to `providers-summary-docs/**`.

These rules are ALWAYS ACTIVE for:
- Provider documentation generation and configuration modules requiring provider metadata extraction.

### Rules

- **R-CF98BB27-001** MUST: Before writing code that consumes external or versioned dependencies, the consumer MUST inspect the repository lock or resolution artifact to determine and verify the exact resolved version.

### Verify

- Discover and run the repository documentation build script to verify successful metadata processing.
- Discover and execute the project linter and test suite targeting documentation utility modules.

**Accept when:**

- The documentation build completes without errors or unhandled metadata parsing exceptions.
- Provider summary documentation accurately reflects the structured data extracted by sphinx_exts.provider_yaml_utils.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration documentation build checks.
- Verified by: Code review validation for any documentation configuration changes.
- Violation handling: Pull requests introducing duplicate provider parsing logic will be blocked until unified under the utility module.
- Exception process: Exceptions must be reviewed by the documentation maintainers and justified by unique schema requirements.
</enforcement>
