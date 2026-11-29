---
version: 2
name: cross-cutting-developer-tooling-automation-utilities-r-c87d
description: "difflib Module Adoption for Sequence Matching and Delta Computation: Developer Tooling Automation Utilities Requiring String"
metadata:
  actual:
    adr_id: c87d0ba4-ec7c-441f-a766-81fb00f89667
    status: accepted
    candidate_group_id: f15776ee-5877-4e35-a99a-fe4aacc3034a
    evidence:
      source: deep
  scope:
    root: dev
    paths:
      - breeze/src/airflow_breeze/**
---

# difflib Module Adoption for Sequence Matching and Delta Computation: Developer Tooling Automation Utilities Requiring String

Scope: applies to `dev/breeze/src/airflow_breeze/**`.

These rules are ALWAYS ACTIVE for:
- Developer tooling, release preparation scripts, and test target selection utilities requiring text difference computation or approximate sequence matching.

### Rules

- **R-C87D0BA4-001** MUST: Developer tooling and automation utilities requiring string sequence comparison, text diff generation, or ratio matching MUST use the core difflib module rather than external third-party diffing dependencies.

### Verify

- Discover and run the project static analysis and test suite targets to ensure diff generation and sequence matching routines execute without errors.
- Discover and execute the dependency audit script to confirm no extraneous third-party diffing packages are declared in dependency manifests.

**Accept when:**

- All unit tests exercising sequence comparison, change classification, and diff output pass cleanly.
- Static analysis validates that no external third-party sequence matching dependencies are imported in developer tooling modules.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks running linting and import rule verification.
- Verified by: Peer review on changes touching developer tooling and release automation modules.
- Violation handling: Continuous integration builds fail if unauthorized third-party diffing dependencies are introduced.
- Violation handling: Code review blocks merge until standard library difflib modules replace redundant external packages.
- Exception process: Submit an architectural review request with comparative benchmark evidence demonstrating that difflib cannot meet documented throughput requirements.
</enforcement>
