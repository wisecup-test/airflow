---
version: 2
name: cross-cutting-sensor-classes-evaluate-service-states-dad3
description: "Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: Sensor Classes Evaluate Service States Poke"
metadata:
  actual:
    adr_id: dad3bc48-90e4-4ce3-b634-c3de3580df02
    status: accepted
    candidate_group_id: 9385dfbf-3600-46f2-9a8f-e17c0a91ecbb
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/**
---

# Alibaba Cloud Provider Hook-Operator-Sensor Module Architecture: Sensor Classes Evaluate Service States Poke

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/**`.

These rules are ALWAYS ACTIVE for:
- Implementation of cloud service operators, sensors, and hooks within provider integration modules
- Components interacting with third-party cloud service endpoints and external SDKs

### Rules

- **R-DAD3BC48-001** MUST: Sensor classes MUST evaluate service states in the poke method by comparing remote statuses against an explicit set of terminal states defined on the Hook or dedicated state enumerations.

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
