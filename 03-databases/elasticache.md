---
service: "Amazon ElastiCache"
service_code: "elasticache"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/elasticache/"
exam_weight: "medium"
---

# Amazon ElastiCache

## Overview
Amazon ElastiCache provides fully managed in-memory data stores compatible with Redis and Memcached. It's used to cache frequently accessed data, reducing database load and improving application response times from milliseconds to microseconds.

## Exam Relevance
- Caching strategies for read-heavy workloads.
- Redis vs Memcached selection.
- Session store for web applications.
- Often paired with RDS or DynamoDB.

## Key Features

### Redis
- Rich data structures (strings, hashes, lists, sets, sorted sets).
- Persistence (snapshots + AOF).
- Replication: Multi-AZ with automatic failover.
- Cluster Mode: Shard data across up to 500 nodes.
- Encryption at rest and in transit.
- AUTH with passwords and IAM authentication.
- Pub/Sub messaging.
- Lua scripting.
- Geospatial support.

### Memcached
- Simple key-value caching.
- Multi-threaded (scales with CPU cores).
- No persistence, no replication, no failover.
- Supports Auto Discovery for node management.

## Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Rich (lists, sets, hashes) | Simple key-value |
| Persistence | Yes (snapshots + AOF) | No |
| Replication | Yes (Multi-AZ) | No |
| Failover | Automatic | Manual |
| Encryption | Yes | No |
| Cluster Mode | Yes (sharding) | No (but multi-node) |
| Multi-threaded | No (single-threaded per shard) | Yes |

## Pros
- Microsecond response times (vs milliseconds for databases).
- Fully managed: patching, backups, failover.
- Reduces load on primary databases.
- Redis supports complex use cases beyond caching.

## Cons
- In-memory = volatile (data loss risk without persistence).
- Must manage cache invalidation (staleness).
- Added architectural complexity.
- Cost is per-node-hour regardless of utilization.

## Pricing Model
- **Per node-hour**: Based on node type (cache.m5, cache.r5, etc.).
- **Data transfer**: Standard AWS rates.
- **Reserved Nodes**: 1yr/3yr for up to 55% savings.
- No charge for data stored (pricing is per-node, not per-GB).

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max nodes (Redis Cluster Mode) | 500 |
| Max node size | ~635 GB RAM |
| Max connections | ~65,000 per node |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| RDS / Aurora | Cache frequently queried data |
| DynamoDB | Cache hot keys to reduce RCU consumption |
| EC2 | Application-level caching |
| Lambda | Session caching, state management |
| CloudWatch | Cache hit/miss metrics, CPU, memory |

## Exam Tips
- **Redis** is almost always the right answer unless they specifically mention "simple caching" + "multi-threaded."
- **Caching strategies**: Lazy Loading (cache-aside) = cache on read miss. Write-Through = cache on every write.
- **Session store** = "stateless application" + "shared session data" → ElastiCache Redis.
- **ElastiCache vs DAX**: DAX is only for DynamoDB. ElastiCache works with any application.
- **Redis Multi-AZ** provides automatic failover — use for production workloads.
- **Memcached** = "simple", "multi-threaded", "no persistence needed", "auto-discovery."
- Know that ElastiCache is **not accessible from the public internet** — must be in VPC.
