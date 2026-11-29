---
version: 2
name: cross-cutting-provider-documentation-configuration-mod-f238
description: "Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Configuration Modules Import Docs"
metadata:
  actual:
    adr_id: f2386033-9f03-41f2-a303-63c05d0ae774
    status: accepted
    candidate_group_id: f2aa9c2d-a93b-4a8a-ac42-5979c9a01b5e
    evidence:
      source: deep
  scope:
    root: providers/apache/drill
    paths:
      - docs/**
---

# Adoption of docs.provider_conf for Provider Documentation Configuration: Provider Documentation Configuration Modules Import Docs

Scope: applies to `providers/apache/drill/docs/**`.

These rules are ALWAYS ACTIVE for:
- Documentation configuration files across provider packages that inherit shared documentation defaults.

### Rules

- **R-F2386033-001** MUST: Provider documentation configuration modules MUST import docs.provider_conf to establish standardized documentation defaults.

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
