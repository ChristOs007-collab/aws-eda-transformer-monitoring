# Event-Driven Transformer Monitoring & Proactive Maintenance on AWS

**Architecture case study | Energy & utilities | Proposed design**

![Industrial Transformer Condition Monitoring](docs/transformer-condition-monitoring.png)

*Conceptual illustration of transformer condition monitoring for proactive maintenance, operational visibility and early fault detection.*


Author: Chris A. Olanrewaju

## Business problem

Unexpected transformer abnormalities can contribute to outages and maintenance costs. This design aims to detect abnormal temperature conditions early, notify operators and retain industrial measurements for maintenance planning. It is monitoring and alerting, not a safety-critical control system.

## Project status

Completed: logical architecture and classroom assignment. Proposed: AWS deployment, integrations, security configuration, tests and operational outcomes. No production deployment or benchmark results are claimed.

## Architecture

![Transformer monitoring architecture](docs/architecture.png)

The image is the latest diagram screenshot available here, not the final exported submission. Replace it with the original Excalidraw PNG when publishing. The screenshot shows one alert DLQ; the proposed design adds a separate telemetry DLQ.

## Architecture walkthrough

### 01 | Operational technology

The transformer is the monitored physical asset. A temperature sensor measures its condition; an industrial gateway collects readings. Greengrass runs on compatible gateway hardware and can filter, aggregate and buffer telemetry when configured. The gateway publishes MQTT messages over TLS to IoT Core. Local protection remains independent of AWS.

### 02 | Cloud ingestion and event routing

IoT Core authenticates devices and receives MQTT telemetry. An IoT rule invokes a validation Lambda. The function checks schema, identity, units and timestamps, classifies severity using approved asset-specific thresholds, and publishes a custom event to EventBridge using PutEvents. EventBridge rules route critical events to the alert queue and all valid readings to the telemetry queue. A critical reading matches both rules.

### 03 | Critical event processing

The SQS alert queue buffers critical events. A Lambda event source mapping polls the queue and invokes the alert processor. The processor publishes to an SNS topic, which delivers notifications to subscribed utility operators by email or SMS where supported. Operators investigate using established procedures; the cloud does not trip the transformer. The alert queue redrive policy moves repeatedly unsuccessful messages to its DLQ.

### 04 | Industrial asset monitoring

A separate SQS telemetry queue buffers all valid readings. Its Lambda consumer maps transformer identifiers to SiteWise asset properties and writes timestamped measurements using BatchPutAssetPropertyValue. A monitoring application reads asset data for equipment health and historical trends. SiteWise replaces DynamoDB for industrial telemetry, not for general incident records. A separate telemetry DLQ is recommended; it is not visible in the supplied screenshot.

### 05 | Security, device management and observability

IAM grants least-privilege permissions to cloud workloads. IoT policies and per-device X.509 certificates govern MQTT access. Device Defender audits and detects abnormal device behavior; Device Management supports fleet inventory and lifecycle operations. CloudWatch collects service metrics, logs and alarms. These are cross-cutting capabilities, not sequential destinations for business events.

## Event contract

Illustrative custom EventBridge event (not an approved transformer operating limit):

```json

{
  "Source": "utility.transformer",
  "DetailType": "TransformerTelemetry",
  "Detail": {
    "eventId": "example-001",
    "transformerId": "TR-001",
    "timestamp": "2026-12-04T12:00:00Z",
    "temperatureC": 95,
    "severity": "CRITICAL"
  }
}

```

The PutEvents API expects Detail as a JSON-encoded string; the example above is a readable logical representation. Use a custom bus. The critical rule matches source, detail-type and detail.severity = CRITICAL; the history rule matches source and detail-type regardless of severity. Invalid readings are excluded from this bus and handled separately. Thresholds are illustrative and require engineering approval.

## Architecture decisions

| Decision | Rationale | Trade-off |
|---|---|---|
| Greengrass at edge | Local processing and buffering | Gateway lifecycle and configuration |
| EventBridge + SQS | Content-based routing plus independent buffering | More services and eventual consistency |
| SiteWise over DynamoDB | Industrial asset models and time-series properties | Asset mapping and specialized service costs |
| SNS for alerts | Decoupled notifications | Delivery is not operator acknowledgement |

## Reliability and delivery semantics

SQS standard queues and EventBridge can deliver duplicates; do not assume ordering or exactly-once processing. Use stable event IDs, idempotent consumers and timestamp-aware writes. Configure visibility timeout, bounded retries, partial batch responses and separate DLQs. EventBridge target delivery failures need their own retry policy and target DLQ; IoT rule and ingestion failures also need explicit handling. Inspect partial PutEvents and SiteWise API failures. Alarm on queue age, DLQ depth, Lambda errors and missing telemetry. Test gateway buffering and reconnect behavior.

## Security and operational boundaries

Segment OT networks from enterprise/cloud networks; use an approved outbound-only path where feasible. Rotate and revoke device certificates, restrict MQTT topics and IAM resources, encrypt queues and stored data, and avoid sensitive operational details in logs. Define incident ownership and alert acknowledgement. No remote switching, protection relay replacement or automated shutdown is in scope.

## Cost and business outcomes

Cost drivers include IoT messages, Greengrass usage, Lambda requests and duration, EventBridge events, SQS requests, SNS delivery, SiteWise ingestion/storage and CloudWatch logs. For 100 transformers reporting once per minute, raw volume is 144,000 readings/day or 4.32 million per 30-day month, before filtering, retries and fan-out. Measure alert latency, missing-reading rate, false positives, queue age and cost per asset. No savings or reliability improvements have been measured.

## Implementation and validation roadmap

Start with synthetic MQTT readings and a test asset model. Deploy IoT rules, Lambda, EventBridge, two queues and SNS using infrastructure as code. Add SiteWise property mappings, security policies and alarms. Test normal and critical readings, malformed input, duplicate delivery, unavailable downstream services, DLQ redrive and reconnect. Validate with OT stakeholders before any field pilot. Define approved thresholds and service-level objectives before production.

## AWS Well-Architected alignment

Operational excellence: monitoring and runbooks. Security: device identity and least privilege. Reliability: independent queues and recovery. Performance efficiency: edge filtering and independent scaling. Cost optimization: measure message and compute usage. Sustainability: avoid unnecessary processing and retention. These are design intentions, not validated outcomes.

## Reference documentation

- [AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)

- [Greengrass](https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html)

- [EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)

- [Lambda with SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

- [IoT SiteWise](https://docs.aws.amazon.com/iot-sitewise/latest/userguide/what-is-sitewise.html)

- [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)

## Repository contents

- `README.md`: architecture case study.

- `docs/architecture.png`: supplied design screenshot.

- `docs/presentation-notes.md`: classroom walkthrough.
