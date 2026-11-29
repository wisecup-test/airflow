---
version: 2
name: cross-cutting-provider-initialization-routines-not-cat-cc66
description: "Runtime Framework Compatibility Validation with packaging.version: Provider Initialization Routines Not Catch Suppress"
metadata:
  actual:
    adr_id: cc66a3c6-13c8-45c3-8bdf-7a963f48cce8
    status: accepted
    candidate_group_id: e1d41e17-407c-4482-b29e-4780ef85e30b
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# Runtime Framework Compatibility Validation with packaging.version: Provider Initialization Routines Not Catch Suppress

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Provider packages and integration modules that depend on host framework runtime capabilities.
- Package initialization routines establishing compatibility boundaries with host framework environments.

### Rules

- **R-CC66A3C6-001** MUST_NOT: Provider initialization routines MUST_NOT catch or suppress compatibility verification failures or allow downstream package code to execute when version requirements are unmet.

### Verify

- Discover the project test runner and execute the automated test suite verifying compatibility boundary enforcement.
- Discover the static analysis and linting scripts to verify adherence to version parsing import conventions.

**Accept when:**

- Runtime compatibility verification raises the designated runtime error when executed against unsupported host framework versions.
- Package initialization succeeds without warning or error when the host framework satisfies the required baseline version.
- Automated test suites covering version compatibility modules execute and pass.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated compatibility test suites validating package initialization against supported and unsupported host framework versions.
- Verified by: Peer code review confirming that new provider integrations invoke standard version verification routines at module boundaries.
- Violation handling: Pull requests introducing provider entrypoints without compatibility validation are rejected during code review.
- Violation handling: Incompatible runtime environments encounter immediate termination with descriptive error notifications upon package import.
- Exception process: Exceptions require documented architectural justification and explicit sign-off from module maintainers confirming cross-version compatibility without verification checks.
</enforcement>
