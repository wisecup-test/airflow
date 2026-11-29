---
version: 2
name: cross-cutting-provider-documentation-modules-not-defin-4749
description: "Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Modules Not Define Standalone"
metadata:
  actual:
    adr_id: 47490838-4a79-4028-ab1b-8ab2bbe12ed9
    status: accepted
    candidate_group_id: f2aa9c2d-a93b-4a8a-ac42-5979c9a01b5e
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Modules Not Define Standalone

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration files across provider packages that inherit shared documentation defaults.

### Rules

- **R-47490838-001** MUST_NOT: Provider documentation modules MUST_NOT define standalone documentation build settings that bypass docs.provider_conf.

### Verify

- Discover and execute the repository documentation build verification command to ensure documentation configuration imports resolve correctly.
- Discover and run the repository static analysis command to verify adherence to shared documentation module standards.

**Accept when:**

- Documentation build completes successfully without configuration resolution errors.
- Provider package metadata correctly reflects the ambient environment variable during documentation compilation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated documentation build validation in continuous integration workflows.
- Verified by: Peer review for changes touching provider documentation configurations.
- Violation handling: Continuous integration build failure blocking merge until documentation configuration complies with the shared module pattern.
- Exception process: Submit an architecture exception request to the documentation and build infrastructure maintainers.
</enforcement>
