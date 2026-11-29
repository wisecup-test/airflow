---
version: 2
name: cross-cutting-operators-sensing-multiple-remote-files-4be1
description: "WebHDFSHook and hdfs Client Protocol Integration: Operators Sensing Multiple Remote Files Retrieve"
metadata:
  actual:
    adr_id: 4be1bd5b-b658-455e-b7a4-a9a739b40413
    status: accepted
    candidate_group_id: 8b18008a-1294-4948-bfef-7126718b8d41
    evidence:
      source: deep
  scope:
    root: providers/apache/hdfs
    paths:
      - src/airflow/**
---

# WebHDFSHook and hdfs Client Protocol Integration: Operators Sensing Multiple Remote Files Retrieve

Scope: applies to `providers/apache/hdfs/src/airflow/**`.

These rules are ALWAYS ACTIVE for:
- Remote file operations, path existence checks, file transfers, and remote log persistence interacting with HDFS clusters over WebHDFS REST endpoints.
- Provider hooks, sensors, and remote log handlers interfacing with distributed filesystem storage.

### Rules

- **R-4BE1BD5B-001** MAY: Operators sensing multiple remote files MAY retrieve client instances via get_conn to execute batch directory listings when individual path probing introduces unacceptable network roundtrip overhead.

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
