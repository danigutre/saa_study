---
service: "Amazon CloudWatch"
service_code: "cloudwatch"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/cloudwatch/"
exam_weight: "high"
---

# Amazon CloudWatch

## Overview
Amazon CloudWatch is AWS's monitoring and observability service. It collects metrics, logs, and events from AWS resources and applications. CloudWatch enables alarms, dashboards, and automated actions based on metric thresholds.

## Exam Relevance
- Monitoring and alarming for almost every service.
- Custom metrics, log analysis, and event-driven actions.
- Trigger Auto Scaling, Lambda, and SNS based on alarms.

## Key Features
- **Metrics**: Standard (5-min) and detailed monitoring (1-min). Custom metrics supported.
- **Alarms**: Trigger actions based on metric thresholds (OK, ALARM, INSUFFICIENT_DATA).
- **Logs**: Collect, store, and query log data. Log Groups, Log Streams, metric filters.
- **Log Insights**: SQL-like query engine for log data.
- **Dashboards**: Custom visualization of metrics and logs.
- **Events / EventBridge**: Schedule or react to state changes (EventBridge is the successor).
- **Synthetics (Canaries)**: Automatic endpoint monitoring.
- **Contributor Insights**: Identify top-N contributors to metrics.
- **Container Insights**: Monitoring for ECS, EKS, and Fargate.
- **Lambda Insights**: Enhanced monitoring for Lambda.
- **Anomaly Detection**: ML-based expected metric bands.

## Pros
- Native integration with all AWS services.
- Rich alerting and automated response capabilities.
- Log Insights for powerful ad-hoc queries.
- Unified monitoring dashboard.

## Cons
- Custom metrics cost money.
- Default 5-minute granularity (detailed = extra cost).
- Log retention is indefinite by default (must configure retention policy to avoid costs).
- Complex pricing with many dimensions.

## Pricing Model
- **Basic metrics**: Free (5-min intervals for most services).
- **Detailed monitoring**: $0.30/metric/month for 1-minute intervals.
- **Custom metrics**: $0.30/metric/month.
- **Alarms**: $0.10/alarm/month (standard resolution).
- **Logs**: $0.50/GB ingested, $0.03/GB stored, $0.005/GB scanned (Log Insights).
- **Dashboards**: $3/dashboard/month.

## Throughput & Limits
- Metrics: Up to 150 custom metrics per PutMetricData call.
- Alarms: 5,000 per region (soft limit).
- Logs: 5 MB/event, 1 MB/PutLogEvents call.
- Retention: 1 day to 10 years (configurable).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | CPU, network, disk metrics (detailed = 1-min) |
| Auto Scaling | Alarms trigger scaling policies |
| Lambda | Function duration, errors, invocations |
| SNS | Alarm notifications |
| EventBridge | Event-driven automation (successor to CW Events) |
| Systems Manager | OpsCenter integration |
| X-Ray | Distributed tracing correlation |

## Exam Tips
- **EC2 memory and disk utilization are NOT default metrics** — you need the CloudWatch Agent for those.
- **CloudWatch Agent**: Install on EC2 for memory, disk, and custom OS metrics.
- **Alarm states**: OK → ALARM → INSUFFICIENT_DATA. Actions trigger on state transitions.
- **Composite Alarms**: Combine multiple alarms with AND/OR logic to reduce noise.
- **Log retention**: Set it explicitly — default is "never expire" (costs accumulate).
- **Metric filters**: Extract metrics from log data (e.g., count ERROR occurrences).
- **CloudWatch vs CloudTrail**: CWatch = performance metrics/logs. CTrail = API audit trail.
- **Unified CloudWatch Agent** replaces the older Logs Agent and monitoring scripts.
