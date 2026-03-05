---
service: "Amazon Timestream"
service_code: "timestream"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/timestream/"
exam_weight: "low"
---

# Amazon Timestream

## Overview
Amazon Timestream is a fully managed, serverless time-series database optimized for storing and analyzing time-stamped data (IoT telemetry, application metrics, DevOps monitoring). It automatically moves recent data to a fast memory store and ages data to a cost-optimized magnetic store.

## Exam Relevance
- "Time-series data", "IoT sensor data", "metrics over time."
- Differentiate from DynamoDB (general NoSQL) and CloudWatch (AWS metrics).

## Key Features
- Purpose-built for time-series data with built-in time analytics functions.
- Automatic tiered storage: memory store (recent/hot) → magnetic store (historical/cold).
- Serverless — auto-scales compute and storage.
- SQL-compatible query interface with time-series extensions.
- Encryption at rest and in transit.

## Pros
- 1000x faster and 1/10th the cost of relational databases for time-series queries.
- Serverless, no capacity planning.
- Automatic data tiering.
- Built-in interpolation, smoothing, and time-series functions.

## Cons
- Highly specialized — only for time-series use cases.
- Not suitable for general-purpose queries or complex joins.
- Limited ecosystem compared to InfluxDB or Prometheus.

## Pricing Model
- **Writes**: Per million writes.
- **Memory store**: Per GB-hour.
- **Magnetic store**: Per GB/month (much cheaper).
- **Queries**: Per GB of data scanned.

## Throughput & Limits
- Scales to trillions of data points.
- Automatic tiering eliminates manual data lifecycle management.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| IoT Core | Ingest IoT telemetry into Timestream |
| Kinesis Data Streams | Stream data into Timestream |
| Lambda | Transform data before/after storage |
| Grafana | Visualization dashboards |
| QuickSight | BI analytics on time-series data |

## Exam Tips
- **"Time-series"** or **"IoT telemetry"** or **"metrics data over time"** = Timestream.
- Don't confuse with CloudWatch Metrics (AWS service monitoring) — Timestream is for application/IoT time-series data.
- Automatic tiering = "memory" for recent data, "magnetic" for old data.
