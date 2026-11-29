---
version: 2
name: cross-cutting-batch-element-insertions-memory-deduplic-25ee
description: "Standard Collection Set In-Memory Accumulation: Batch Element Insertions Memory Deduplication Use"
metadata:
  actual:
    adr_id: 25ee714d-58a6-4d2a-8838-2a6a86529154
    status: accepted
    candidate_group_id: 9ebf4ac4-65ae-4795-a3dc-1bb328387a3f
    evidence:
      source: deep
  scope:
    root: dev
    paths:
      - breeze/src/airflow_breeze/**
      - ide_setup/**
      - registry/**
      - stats/**
      - validate_version_added_fields_in_config.py
---

# Standard Collection Set In-Memory Accumulation: Batch Element Insertions Memory Deduplication Use

Scope: applies to `dev/breeze/src/airflow_breeze/**`, `dev/ide_setup/**`, `dev/registry/**`, `dev/stats/**`, `dev/validate_version_added_fields_in_config.py`.

These rules are ALWAYS ACTIVE for:
- Standalone maintenance automation scripts
- Local developer tooling and build utility modules

### Rules

- **R-25EE714D-001** MUST: Batch element insertions for in-memory deduplication MUST use set addition operations with immutable identifiers.

### Verify

- Discover and run the project static analysis and test suite using the project-configured execution scripts.
- Execute repository test suites targeting maintenance automation and utility modules to confirm deterministic data collection behavior.

**Accept when:**

- Static verification passes without reporting unhandled collection mutation or data access errors.
- Automated tests confirm that in-memory collections correctly isolate and deduplicate elements across execution runs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static code analysis and linter checks run during continuous integration.
- Verified by: Peer code review for changes in maintenance and build automation routines.
- Violation handling: Pull requests introducing persistent storage dependencies for transient collection tasks will be requested to use in-memory collections.
- Exception process: Exceptions require review by the engineering team when durable storage or distributed coordination is strictly required.
</enforcement>
