---
version: 2
name: cross-cutting-bundle-implementations-utilize-centraliz-f44c
description: "HashiCorp go-plugin DAG Bundle Contract Architecture: Bundle Implementations Utilize Centralized Registry Register"
metadata:
  actual:
    adr_id: f44c6d72-7f2d-43a4-8317-780ab46784b9
    status: accepted
    candidate_group_id: a5a5e46e-a87d-41de-a477-56792ab9d164
    evidence:
      source: deep
  scope:
    root: go-sdk
    paths:
      - bundle/bundlev1/**
      - dags/**
      - edge/**
      - example/bundle/**
      - internal/**
      - pkg/**
      - sdk/**
---

# HashiCorp go-plugin DAG Bundle Contract Architecture: Bundle Implementations Utilize Centralized Registry Register

Scope: applies to `go-sdk/bundle/bundlev1/**`, `go-sdk/dags/**`, `go-sdk/edge/**`, `go-sdk/example/bundle/**`, `go-sdk/internal/**`, `go-sdk/pkg/**`, `go-sdk/sdk/**`.

These rules are ALWAYS ACTIVE for:
- DAG bundle implementations providing task and DAG definitions to the Go SDK worker runtime.
- Out-of-process execution boundaries between the worker host and bundle plugins.

### Rules

- **R-F44C6D72-001** SHOULD: Bundle implementations SHOULD utilize a centralized bundle registry to register tasks and DAGs dynamically before serving workload requests across the plugin transport.

### Verify

- Discover and run the test suite for plugin client and server contract implementations from the project repository configuration.
- Discover and execute the repository static analysis and linting checks to verify interface compliance.

**Accept when:**

- All plugin client and server test suites pass without contract mismatches or runtime panics.
- Subprocess lifecycle tests verify that plugins terminate cleanly upon host shutdown or context cancellation.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated contract testing and integration test suites executed during continuous integration.
- Verified by: Architecture and code reviews for modifications to bundle interfaces or gRPC definitions.
- Violation handling: Build failures triggered when contract signatures or plugin registrations deviate from the defined interface.
- Violation handling: Rejection of pull requests that bypass the out-of-process plugin boundary.
- Exception process: Architectural review submission detailing performance or operational justification for alternative execution models, requiring approval from the core SDK maintainers.
</enforcement>
