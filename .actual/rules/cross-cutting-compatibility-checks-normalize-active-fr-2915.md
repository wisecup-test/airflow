---
version: 2
name: cross-cutting-compatibility-checks-normalize-active-fr-2915
description: "Runtime Framework Compatibility Validation with packaging.version: Compatibility Checks Normalize Active Framework Version"
metadata:
  actual:
    adr_id: 291518ad-db95-4cc0-83f0-ed2acb49a645
    status: accepted
    candidate_group_id: e1d41e17-407c-4482-b29e-4780ef85e30b
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/providers/apache/hdfs/**
---

# Runtime Framework Compatibility Validation with packaging.version: Compatibility Checks Normalize Active Framework Version

Scope: applies to `providers/apache/hdfs/src/airflow/providers/apache/hdfs/**`.

These rules are ALWAYS ACTIVE for:
- Provider packages and integration modules that depend on host framework runtime capabilities.
- Package initialization routines establishing compatibility boundaries with host framework environments.

### Rules

- **R-291518AD-001** SHOULD: Compatibility checks SHOULD normalize the active framework version using the base_version attribute before comparison to prevent pre-release or build metadata from triggering false incompatibility rejections.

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
