---
version: 2
name: cross-cutting-version-compatibility-routines-isolate-p-f109
description: "packaging.version Adoption for Runtime Version Compatibility Enforcement: Version Compatibility Routines Isolate Parsing Protocols"
metadata:
  actual:
    adr_id: f1092da3-8836-4871-a529-f13a3ba69283
    status: accepted
    candidate_group_id: e7564560-58b6-4bf2-986b-bfe867cbbe31
    evidence:
      source: deep
  scope:
    root: providers/apache/livy
    paths:
      - src/airflow/providers/apache/livy/**
---

# packaging.version Adoption for Runtime Version Compatibility Enforcement: Version Compatibility Routines Isolate Parsing Protocols

Scope: applies to `providers/apache/livy/src/airflow/providers/apache/livy/**`.

These rules are ALWAYS ACTIVE for:
- Provider packages and integration modules that interface with the host framework runtime.
- Package initialization routines and version compatibility adapter modules.

### Rules

- **R-F1092DA3-001** SHOULD: Version compatibility routines SHOULD isolate version parsing protocols within dedicated compatibility helpers such as get_base_airflow_version_tuple rather than distributing inline version comparisons across functional components.

### Verify

- Discover the repository test execution configuration and run the test suite covering provider initialization and version compatibility.
- Execute the repository static analysis and linting targets to verify compliance with version parsing conventions.

**Accept when:**

- The test suite validates that supported host versions import cleanly and unsupported host versions raise RuntimeError during import.
- Static analysis confirms packaging.version is utilized consistently for all version comparisons across provider modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test matrix running provider packages across supported and unsupported host framework versions.
- Verified by: Static analysis linters checking for prohibited raw string splitting or custom version comparison routines.
- Violation handling: Code review rejection for any pull request implementing custom or ad-hoc version comparison logic.
- Violation handling: Automated continuous integration pipeline failures blocking merge if version compatibility checks fail to trigger on out-of-spec host environments.
- Exception process: Proposals to bypass runtime version validation require written architectural justification and sign-off by the framework maintainers.
</enforcement>
