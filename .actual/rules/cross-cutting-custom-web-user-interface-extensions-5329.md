---
version: 2
name: cross-cutting-custom-web-user-interface-extensions-5329
description: "Flask-AppBuilder View Exposure via AirflowPlugin: Custom Web User Interface Extensions Contributing"
metadata:
  actual:
    adr_id: 53299a01-1bd6-4b82-bbfd-ce968d4f6be9
    status: accepted
    candidate_group_id: 0d5f5795-258d-43b1-94ca-f508a61bab56
    evidence:
      source: deep
  scope:
    root: airflow-core
    paths:
      - docs/empty_plugin/**
---

# Flask-AppBuilder View Exposure via AirflowPlugin: Custom Web User Interface Extensions Contributing

Scope: applies to `airflow-core/docs/empty_plugin/**`.

These rules are ALWAYS ACTIVE for:
- Custom UI plugin implementations contributing HTTP endpoints or web views to the host application interface.

### Rules

- **R-53299A01-001** MUST: All custom web user interface extensions contributing endpoints to the application boundary MUST inherit from Flask-AppBuilder BaseView and register instances via the AirflowPlugin appbuilder_views collection.

### Verify

- Discover the repository test runner from project configuration and execute test suites targeting plugin registration and view endpoints.
- Discover the static analysis tool configured in the repository and run boundary verification rules checking plugin view inheritance and permission decorators.

**Accept when:**

- All plugin view endpoints register under the application view hierarchy with role-based access decorators applied.
- Automated verification confirms no unsecured or unannotated public view methods exist within custom plugin classes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checking for required authorization decorators on all exposed view methods.
- Verified by: Automated integration tests validating plugin view registration and endpoint access boundaries.
- Violation handling: Pull requests introducing view methods without proper access decorators or non-standard plugin registration are blocked.
- Exception process: Submit an architectural review request to the security and architecture teams for headless or non-standard view routing.
</enforcement>
