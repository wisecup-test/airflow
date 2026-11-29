---
version: 2
name: cross-cutting-before-developing-modifying-modules-that-1a48
description: "HiveCliHook Dry-Run EXPLAIN Query Validation Strategy: Before Developing Modifying Modules That Rely"
metadata:
  actual:
    adr_id: 1a48d998-12cb-4fe7-baa6-256938e49626
    status: accepted
    candidate_group_id: c01ee836-1177-4438-8384-ead6f52761a5
    evidence:
      source: deep
  scope:
    root: providers/apache/hive
    paths:
      - src/airflow/providers/apache/hive/hooks/**
---

# HiveCliHook Dry-Run EXPLAIN Query Validation Strategy: Before Developing Modifying Modules That Rely

Scope: applies to `providers/apache/hive/src/airflow/providers/apache/hive/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Database and query engine client hooks that implement pre-flight query validation or dry-run execution routines.

### Rules

- **R-1A48D998-001** MUST: Before developing or modifying modules that rely on versioned third-party interfaces, developers MUST inspect the authoritative project dependency lock artifact to determine the exact pinned version and confirm API compatibility against official documentation.

### Verify

- find . -type f -exec grep -l 'test_hql' {} + | wc -l
- git diff --name-only HEAD~1 | xargs -r grep -n 'def test_' || true

**Accept when:**

- Pre-flight query validation methods execute explain queries without generating persistent state changes in the catalog.
- Runtime hook implementations do not substitute for formal automated test suites in dedicated test directories.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis and automated pull request code reviews
- Verified by: Architectural module boundary linters in continuous integration pipelines
- Violation handling: Flag pull requests introducing test harnesses inside operational client hooks for architectural redesign.
- Violation handling: Reject code changes that introduce unvalidated query execution in pre-flight routines.
- Exception process: Submit an architecture exception request detailing why engine-level dry-run capabilities cannot be decoupled from the client hook.
- Exception process: Obtain approval from the Data Platform and Quality Engineering leads.
</enforcement>
