---
version: 2
name: cross-cutting-engineers-discover-repository-dependency-4d6e
description: "logging Module Logger Instantiation and Operational Diagnostics: Engineers Discover Repository Dependency Manifest Lock"
metadata:
  actual:
    adr_id: 4d6e0c5a-fde5-45f8-a831-0117ff4ab3ad
    status: accepted
    candidate_group_id: 7d34fd84-2755-4447-9438-390ecd7c3aa1
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# logging Module Logger Instantiation and Operational Diagnostics: Engineers Discover Repository Dependency Manifest Lock

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Task execution components including operators and asynchronous triggers handling external service messaging.
- Lifecycle cleanup routines and error handling blocks requiring operational diagnostic tracing.

### Rules

- **R-4D6E0C5A-001** MUST: Engineers MUST discover the repository dependency manifest and lock artifact to verify the runtime environment matches the resolved version requirements before consuming external logging extensions.

### Verify

- Discover the project test runner and execute the test suite covering operator and trigger logging behaviors.
- Discover and run the repository linter and static analysis checks to verify logger call signatures and ensure no unformatted standard output statements exist.

**Accept when:**

- All discovered static analysis checks confirm that operational reporting utilizes getLogger instances without direct standard output calls.
- Discovered test suites pass with complete verification of exception capture during asynchronous cleanup routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines detecting prohibited direct output calls.
- Verified by: Peer code reviews verifying appropriate logger instantiation and exception capture flags.
- Violation handling: Pull requests containing unapproved standard output calls or unhandled cleanup exceptions are blocked from merging.
- Violation handling: Code review comments identify missing logger contexts and require alignment with logging standards.
- Exception process: Exceptions must be submitted via architectural review with documented justification for custom streaming or diagnostic channels.
</enforcement>
