---
version: 2
name: cross-cutting-direct-instantiation-insecureclient-kerb-ccf4
description: "WebHDFSHook and hdfs Client Protocol Integration: Direct Instantiation Insecureclient Kerberosclient Outside Webhdfshook"
metadata:
  actual:
    adr_id: ccf4c2c9-b599-4542-a47a-25070f9a3adf
    status: accepted
    candidate_group_id: 8b18008a-1294-4948-bfef-7126718b8d41
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/**
---

# WebHDFSHook and hdfs Client Protocol Integration: Direct Instantiation Insecureclient Kerberosclient Outside Webhdfshook

Scope: applies to `providers/apache/hdfs/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- Remote file operations, path existence checks, file transfers, and remote log persistence interacting with HDFS clusters over WebHDFS REST endpoints.
- Provider hooks, sensors, and remote log handlers interfacing with distributed filesystem storage.

### Rules

- **R-CCF4C2C9-001** MUST_NOT: Direct instantiation of InsecureClient or KerberosClient outside of WebHDFSHook MUST NOT be permitted; all sensor operators, remote log handlers, and asset integrations MUST access filesystem clients through the hook interface.

### Verify

- Discover the project test runner and execute unit tests targeting the hook and sensor modules to verify connection establishment and error handling.
- Discover and run the project static analysis and linting suite across provider modules to confirm compliance with typing and contract conventions.

**Accept when:**

- All unit and integration test suites validating remote filesystem hook operations and sensor poking logic execute with zero failures.
- Static type checkers and code linters report no violations against hook abstractions and protocol client interfaces.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipelines validating unit test execution against mocked WebHDFS endpoints.
- Verified by: Static analysis and architectural lint checks verifying that all external filesystem calls route through authorized hook interfaces.
- Verified by: Peer review during code integration.
- Violation handling: Continuous integration failure for direct client instantiations or bypassed hook methods.
- Violation handling: Mandatory refactoring of unencapsulated protocol calls prior to code review approval.
- Exception process: Submission of an architectural review request detailing technical constraints preventing hook adoption.
- Exception process: Formal approval documented by the platform engineering lead.
</enforcement>
