---
version: 2
name: cross-cutting-authentication-hooks-not-hardcode-extern-f742
description: "Authentication Credential Extraction and Signature Binding via inspect and functools: Authentication Hooks Not Hardcode External Endpoint"
metadata:
  actual:
    adr_id: f7422db8-9d6a-4edb-b13c-df12a4ad8b75
    status: accepted
    candidate_group_id: c2588128-aaef-413a-8615-d46fbcf4224c
    evidence:
      source: deep
  scope:
    root: providers/alibaba
    paths:
      - src/airflow/providers/alibaba/cloud/hooks/**
---

# Authentication Credential Extraction and Signature Binding via inspect and functools: Authentication Hooks Not Hardcode External Endpoint

Scope: applies to `providers/alibaba/src/airflow/providers/alibaba/cloud/hooks/**`.

These rules are ALWAYS ACTIVE for:
- Storage service hook classes managing external authenticated connections
- Invocation wrappers handling parameter binding and validation for client methods

### Rules

- **R-F7422DB8-001** MUST_NOT: Authentication hooks MUST NOT hardcode external endpoint addresses or default credential tokens within invocation call sites.

### Verify

- Discover and run the repository test suite targeting authentication hooks and connection resolution.
- Discover and execute repository linting and static analysis checks to verify function signature bindings.

**Accept when:**

- Client connection initialization succeeds when valid authentication credentials and endpoints are supplied in connection configuration.
- Method signature binding correctly extracts and validates required parameters across both positional and keyword invocations.
- Missing credentials or invalid parameters raise controlled validation errors rather than unhandled exceptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test suites verifying connection credential resolution and hook method invocation.
- Verified by: Peer code review auditing security practices for credential extraction and parameter introspection.
- Violation handling: Pull requests passing raw credentials in function signatures or bypassing centralized connection configuration must be blocked.
- Violation handling: Invocations failing signature validation must be refactored to align with standard parameter binding conventions.
- Exception process: Submit an architectural review request documenting specific limitations of centralized connection configuration for alternative authentication mechanisms.
</enforcement>
