---
version: 2
name: cross-cutting-modules-utilize-logging-library-logger-33fb
description: "logging Module Logger Instantiation and Operational Diagnostics: Modules Utilize Logging Library Logger Instances"
metadata:
  actual:
    adr_id: 33fbde16-5987-4620-b00d-eec16b0bde44
    status: accepted
    candidate_group_id: 7d34fd84-2755-4447-9438-390ecd7c3aa1
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# logging Module Logger Instantiation and Operational Diagnostics: Modules Utilize Logging Library Logger Instances

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- Task execution components including operators and asynchronous triggers handling external service messaging.
- Lifecycle cleanup routines and error handling blocks requiring operational diagnostic tracing.

### Rules

- **R-33FBDE16-001** MUST: Modules MUST utilize logging library logger instances obtained via getLogger for all operational event emissions, runtime status notifications, and exception disclosures rather than unformatted stdout streams.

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
