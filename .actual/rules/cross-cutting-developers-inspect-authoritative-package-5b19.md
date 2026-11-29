---
version: 2
name: cross-cutting-developers-inspect-authoritative-package-5b19
description: "Adoption of airflow.providers.common.compat.sdk for Provider SDK Abstraction: Developers Inspect Authoritative Package Lock Artifact"
metadata:
  actual:
    adr_id: 5b19864c-e5a9-4046-a1ab-7c3997259a9a
    status: accepted
    candidate_group_id: 7e563d99-485e-4d9d-a416-bbd1b6aa7cf3
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adoption of airflow.providers.common.compat.sdk for Provider SDK Abstraction: Developers Inspect Authoritative Package Lock Artifact

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- All provider modules including hooks, operators, sensors, and operator links that consume core execution and runtime contracts.

### Rules

- **R-5B19864C-001** MUST: Developers MUST inspect the authoritative package lock artifact in the repository to resolve the exact dependency versions and verify public interface availability before integrating SDK compatibility calls.

### Verify

- Discover and run the repository static analysis and import validation suite to confirm that all provider SDK dependencies resolve through the designated compatibility module.
- Execute the project automated test suite for provider components to validate operator execution, hook authentication, and sensor polling behaviors.
- Run the repository contract verification suite to ensure operator links correctly serialize and persist log view metadata.

**Accept when:**

- All provider hooks, operators, sensors, and operator links successfully import and execute against the compatibility SDK interface without missing symbol errors.
- Repository verification suites for provider integrations pass completely across the configured execution matrix.
- Static import analysis confirms zero direct imports of superseded core internals within the provider scope.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines running static analysis and import linting rules.
- Verified by: Pull request architectural code reviews validating compliance with provider module standards.
- Violation handling: Pull requests containing unapproved direct imports of core platform internals are blocked from merging until redirected through the compatibility SDK module.
- Exception process: Exceptions require written architectural justification and approval from the provider maintainers documenting why the compatibility module cannot fulfill the contract requirement.
</enforcement>
