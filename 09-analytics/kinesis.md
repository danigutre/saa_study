---
service: "Amazon Kinesis"
service_code: "kinesis"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/kinesis/"
exam_weight: "high"
---

# Amazon Kinesis

## Overview
Amazon Kinesis is a family of services for real-time streaming data collection, processing, and analysis. It includes Data Streams, Data Firehose, Data Analytics, and Video Streams.

## Exam Relevance
- Real-time data streaming and processing.
- Data Streams vs Firehose — know the difference!
- IoT, clickstream, log ingestion scenarios.

## Key Features

### Kinesis Data Streams
- **Real-time** ingestion (~200ms latency).
- **Shards**: Unit of capacity. 1 MB/s in, 2 MB/s out per shard.
- **Retention**: 24 hours (default) up to 365 days.
- **Consumers**: Lambda, KCL applications, Kinesis Data Analytics.
- **Enhanced fan-out**: Dedicated 2 MB/s per consumer per shard.
- You manage capacity (shard count).

### Kinesis Data Firehose
- **Near-real-time** delivery (60-second buffer minimum).
- **Zero administration** — no shards to manage.
- **Destinations**: S3, Redshift, OpenSearch, Splunk, HTTP endpoints.
- **Transforms**: Lambda function for transformation before delivery.
- Auto-scales.

### Kinesis Data Analytics
- SQL or Apache Flink on streaming data.
- Real-time analytics, anomaly detection, aggregation.

### Kinesis Video Streams
- Stream video from devices for analytics or ML.

## Pros
- Real-time data processing at scale.
- Firehose is fully managed with zero admin.
- Multiple consumer support (Data Streams).
- 365-day replay (Data Streams).

## Cons
- Data Streams: manual shard management.
- Firehose: not truly real-time (~60s minimum buffer).
- Shard splitting/merging is manual and slow.
- Cost can scale with shard count.

## Pricing Model
- **Data Streams**: $0.015/shard/hour + $0.014/million PUT payload units. Enhanced fan-out: $0.013/consumer/shard/hour.
- **Firehose**: $0.029/GB ingested (first 500 TB). Data transformation charged separately.
- **Data Analytics**: Per KPU-hour ($0.11/KPU/hour).

## Throughput & Limits
- **Data Streams shard**: 1 MB/s in (1,000 records/sec), 2 MB/s out.
- **Max record size**: 1 MB.
- **Firehose**: Auto-scales, buffer size 1–128 MB, buffer interval 60–900s.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Firehose delivery destination |
| Redshift | Firehose delivers to Redshift (via S3 COPY) |
| Lambda | Process stream records or transform Firehose data |
| OpenSearch | Firehose delivers for search/analytics |
| IoT Core | Stream IoT data to Kinesis |
| CloudWatch | Monitoring stream metrics |

## Exam Tips
- **"Real-time"** = Kinesis Data Streams (sub-second). **"Near-real-time to S3"** = Firehose.
- **Data Streams** = you manage shards. **Firehose** = fully managed, auto-scales.
- **Firehose destinations**: S3, Redshift, OpenSearch, Splunk, HTTP. NOT DynamoDB, NOT directly.
- **Data Streams consumers**: Lambda, KCL, Kinesis Data Analytics, Firehose.
- **Replay**: Data Streams can replay data (retention up to 365 days). Firehose CANNOT replay.
- **Enhanced fan-out** = dedicated throughput per consumer (2 MB/s per shard per consumer).
- **SQS vs Kinesis**: SQS = decoupling, per-message. Kinesis = streaming, ordering, replay, multiple consumers.
