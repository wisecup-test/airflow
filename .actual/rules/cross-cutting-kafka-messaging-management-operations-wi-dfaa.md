---
version: 2
name: cross-cutting-kafka-messaging-management-operations-wi-dfaa
description: "Adoption of confluent_kafka Client Integration with Deferrable Triggers in Kafka Provider: Kafka Messaging Management Operations Within Provider"
metadata:
  actual:
    adr_id: dfaaaffb-14cb-44d7-8ba7-8423f164cfb8
    status: accepted
    candidate_group_id: f1653390-76b0-447d-8b5f-85fbf11e29b0
    evidence:
      source: deep
  scope:
    root: providers/apache/kafka
    paths:
      - src/airflow/providers/apache/kafka/**
---

# Adoption of confluent_kafka Client Integration with Deferrable Triggers in Kafka Provider: Kafka Messaging Management Operations Within Provider

Scope: applies to `providers/apache/kafka/src/airflow/providers/apache/kafka/**`.

These rules are ALWAYS ACTIVE for:
- All operators, sensors, hooks, and triggers within the Kafka provider module.
- Any workflow integration task interacting with Kafka brokers, topics, or message streams.

### Rules

- **R-DFAAAFFB-001** MUST: All Kafka messaging and management operations within the provider MUST encapsulate confluent_kafka client bindings through dedicated hook abstractions including KafkaConsumerHook, KafkaProducerHook, and KafkaAdminClientHook rather than directly instantiating client objects in operators or sensors.

### Verify

- sh -c 'git grep -l "confluent_kafka" | grep -v -E "test" >/dev/null || exit 1'
- sh -c 'git grep -E "KafkaConsumerHook|KafkaProducerHook|KafkaAdminClientHook" >/dev/null || exit 1'
- sh -c 'PROJECT_TEST_RUNNER=$(git ls-files | grep -E "(test|check)" | head -n 1); test -n "$PROJECT_TEST_RUNNER"'

**Accept when:**

- All Kafka provider components route client interactions through KafkaBaseHook subclasses without direct external client construction.
- Deferrable triggers and sensors execute consumer polling via asynchronous execution adapters and cleanly shut down resources upon exit.
- Verification test suites and static analysis checks discoverable in the repository pass without integrity violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis rules verifying that direct confluent_kafka client constructors are confined to hook modules.
- Verified by: Continuous integration unit and integration test discovery suites validating hook delegation, trigger serialization, and operator execution.
- Verified by: Peer code review enforcement during merge request evaluations for the provider package.
- Violation handling: Static analysis failures blocking automated merge validation when unauthorized direct driver calls are detected.
- Violation handling: Rejection of pull requests that implement blocking message wait loops without deferrable trigger support.
- Violation handling: Mandated refactoring to delegate client interactions through corresponding hook abstractions.
- Exception process: Submit an architectural review request with justification detailing why standard hook abstractions or deferrable triggers cannot support the integration requirement.
- Exception process: Obtain formal sign-off from the framework engineering maintainers prior to merging unmediated driver calls.
- Exception process: Document all approved exceptions in the repository architecture registry with scheduled review milestones.
</enforcement>
