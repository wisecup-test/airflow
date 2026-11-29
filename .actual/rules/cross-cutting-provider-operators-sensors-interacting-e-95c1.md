---
version: 2
name: cross-cutting-provider-operators-sensors-interacting-e-95c1
description: "Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Provider Operators Sensors Interacting External Cloud"
metadata:
  actual:
    adr_id: 95c19420-c2eb-4446-a877-5560d3a7170f
    status: accepted
    candidate_group_id: 7a366cfe-7031-424a-9914-2ff5d3e3dd80
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Provider Operators Sensors Interacting External Cloud

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Airflow provider operator and sensor implementations managing remote cloud connections.
- Remote log handlers requiring lazy connection initialization and bucket configuration parsing.
- Provider hook decorators providing parameter default fallbacks and signature binding.

### Rules

- **R-95C19420-001** MUST: Provider operators and sensors interacting with external cloud services MUST use functools cached_property to expose and memoize service hook instances lazily upon first access.

### Verify

- test_runner="$(find . -maxdepth 3 -type f -executable -name "*test*" | head -n 1)"; [ -n "${test_runner}" ] && "${test_runner}"
- lint_runner="$(find . -maxdepth 3 -type f -executable -name "*lint*" | head -n 1)"; [ -n "${lint_runner}" ] && "${lint_runner}"
- type_checker="$(find . -maxdepth 3 -type f -executable -name "*check*" | head -n 1)"; [ -n "${type_checker}" ] && "${type_checker}"

**Accept when:**

- All unit tests for provider operators, sensors, hooks, and logging handlers pass successfully via the project test runner.
- Static analysis confirms hook properties in provider operators and sensors use cached_property without eager constructor instantiation.
- All hook-level decorators retain original callable signatures and pass type checking.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration static analysis rules checking for unauthorized eager client instantiation in constructors.
- Verified by: Pull request code reviews verifying appropriate use of cached_property and functools wraps.
- Violation handling: Pull requests introducing eager connection calls in constructors or manual caching boilerplate will be rejected during automated checks and review.
- Exception process: Architectural exceptions require approval from provider module maintainers with documented justification explaining why deferred caching is unsuitable.
</enforcement>
