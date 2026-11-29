---
version: 2
name: cross-cutting-class-constructors-provider-operators-se-767f
description: "Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Class Constructors Provider Operators Sensors Remote"
metadata:
  actual:
    adr_id: 767f7c75-4645-4c94-b35e-1e1c318ffd20
    status: accepted
    candidate_group_id: 7a366cfe-7031-424a-9914-2ff5d3e3dd80
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Adoption of functools for Deferred Hook Property Evaluation and Decorator Metadata Preservation: Class Constructors Provider Operators Sensors Remote

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Airflow provider operator and sensor implementations managing remote cloud connections.
- Remote log handlers requiring lazy connection initialization and bucket configuration parsing.
- Provider hook decorators providing parameter default fallbacks and signature binding.

### Rules

- **R-767F7C75-001** MUST_NOT: Class constructors of provider operators, sensors, and remote log handlers MUST_NOT instantiate external client hooks or establish network connections directly within initialization routines.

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
