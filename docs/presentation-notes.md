# Classroom presentation guide

My use case addresses unexpected transformer abnormalities in the utility industry. The proposed architecture uses sensor events to enable early operator notification and historical asset monitoring. It separates the physical substation from cloud processing and keeps safety-critical protection local.

## 01 | Operational technology
The transformer is the monitored physical asset. A temperature sensor measures its condition; an industrial gateway collects readings. Greengrass runs on compatible gateway hardware and can filter, aggregate and buffer telemetry when configured. The gateway publishes MQTT messages over TLS to IoT Core. Local protection remains independent of AWS.

## 02 | Cloud ingestion and event routing
IoT Core authenticates devices and receives MQTT telemetry. An IoT rule invokes a validation Lambda. The function checks schema, identity, units and timestamps, classifies severity using approved asset-specific thresholds, and publishes a custom event to EventBridge using PutEvents. EventBridge rules route critical events to the alert queue and all valid readings to the telemetry queue. A critical reading matches both rules.

## 03 | Critical event processing
The SQS alert queue buffers critical events. A Lambda event source mapping polls the queue and invokes the alert processor. The processor publishes to an SNS topic, which delivers notifications to subscribed utility operators by email or SMS where supported. Operators investigate using established procedures; the cloud does not trip the transformer. The alert queue redrive policy moves repeatedly unsuccessful messages to its DLQ.

## 04 | Industrial asset monitoring
A separate SQS telemetry queue buffers all valid readings. Its Lambda consumer maps transformer identifiers to SiteWise asset properties and writes timestamped measurements using BatchPutAssetPropertyValue. A monitoring application reads asset data for equipment health and historical trends. SiteWise replaces DynamoDB for industrial telemetry, not for general incident records. A separate telemetry DLQ is recommended; it is not visible in the supplied screenshot.

## 05 | Security, device management and observability
IAM grants least-privilege permissions to cloud workloads. IoT policies and per-device X.509 certificates govern MQTT access. Device Defender audits and detects abnormal device behavior; Device Management supports fleet inventory and lifecycle operations. CloudWatch collects service metrics, logs and alarms. These are cross-cutting capabilities, not sequential destinations for business events.

## Reliability and delivery semantics
SQS standard queues and EventBridge can deliver duplicates; do not assume ordering or exactly-once processing. Use stable event IDs, idempotent consumers and timestamp-aware writes. Configure visibility timeout, bounded retries, partial batch responses and separate DLQs. EventBridge target delivery failures need their own retry policy and target DLQ; IoT rule and ingestion failures also need explicit handling. Inspect partial PutEvents and SiteWise API failures. Alarm on queue age, DLQ depth, Lambda errors and missing telemetry. Test gateway buffering and reconnect behavior.

## Security and operational boundaries
Segment OT networks from enterprise/cloud networks; use an approved outbound-only path where feasible. Rotate and revoke device certificates, restrict MQTT topics and IAM resources, encrypt queues and stored data, and avoid sensitive operational details in logs. Define incident ownership and alert acknowledgement. No remote switching, protection relay replacement or automated shutdown is in scope.

## Cost and business outcomes
Cost drivers include IoT messages, Greengrass usage, Lambda requests and duration, EventBridge events, SQS requests, SNS delivery, SiteWise ingestion/storage and CloudWatch logs. For 100 transformers reporting once per minute, raw volume is 144,000 readings/day or 4.32 million per 30-day month, before filtering, retries and fan-out. Measure alert latency, missing-reading rate, false positives, queue age and cost per asset. No savings or reliability improvements have been measured.

## Implementation and validation roadmap
Start with synthetic MQTT readings and a test asset model. Deploy IoT rules, Lambda, EventBridge, two queues and SNS using infrastructure as code. Add SiteWise property mappings, security policies and alarms. Test normal and critical readings, malformed input, duplicate delivery, unavailable downstream services, DLQ redrive and reconnect. Validate with OT stakeholders before any field pilot. Define approved thresholds and service-level objectives before production.

## Questions and answers

**Why EDA?**

Independent consumers react to events without the sensor knowing their identities. New consumers can be added without changing the producer.

**Why EventBridge and SQS?**

EventBridge selects destinations using rules; SQS buffers work and supports independent processing and retries.

**What happens on a critical reading?**

Both rules match: operators are notified and the measurement is stored. A normal reading only follows the history branch.

**What if connectivity fails?**

Configured Greengrass components can continue local processing and buffer data within storage limits. Cloud alerts may be delayed; local protection remains independent.

**Why SiteWise?**

It models industrial assets and timestamped properties, reducing custom data modelling compared with DynamoDB.

**What if Lambda fails?**

The SQS message becomes visible again after the visibility timeout; repeated failures can move it to a DLQ. Idempotency is required.

**Is this predictive maintenance?**

It supports proactive condition monitoring and historical analysis. Predictive models and validated forecasts are future work.

**Is it deployed?**

No deployment is claimed. The completed deliverable is the logical architecture; implementation and tests are proposed.