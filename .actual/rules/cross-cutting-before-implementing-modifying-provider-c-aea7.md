---
version: 2
name: cross-cutting-before-implementing-modifying-provider-c-aea7
description: "Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: Before Implementing Modifying Provider Components Relying"
metadata:
  actual:
    adr_id: aea75eef-f3c1-4820-b417-8b899ccac1bd
    status: accepted
    candidate_group_id: 9385dfbf-3600-46f2-9a8f-e17c0a91ecbb
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: Before Implementing Modifying Provider Components Relying

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of cloud service operators, sensors, and hooks within provider integration modules
- Components interacting with third-party cloud service endpoints and external SDKs

### Rules

- **R-AEA75EEF-001** MUST: Before implementing or modifying provider components relying on versioned external dependencies, the consumer MUST inspect the repository dependency manifest and lock artifact to determine and adhere to the exact resolved library versions.

### Verify

- test_runner=$(find . -maxdepth 3 -perm -111 -type f -name "*test*" | head -n 1); if [ -n "$test_runner" ]; then "$test_runner"; fi
- linter=$(find . -maxdepth 3 -perm -111 -type f -name "*lint*" | head -n 1); if [ -n "$linter" ]; then "$linter"; fi

**Accept when:**

- All provider integration tests pass when executing the discovered test suite
- All Hook, Operator, and Sensor classes adhere to base inheritance and cached property requirements without static analysis violations

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites
- Verified by: Static code analysis inspection
- Verified by: Peer review during code contribution workflows
- Violation handling: Pull requests containing provider components that bypass Hook abstractions or omit cancellation lifecycle methods will be blocked from merging until corrected.
- Exception process: Architectural exceptions require formal review and approval by provider integration maintainers with documented justification in the project issue tracker.
</enforcement>
