---
category: "Databases"
category_code: "03-databases"
---

# Database Services

AWS offers purpose-built databases for different data models and access patterns. The exam expects you to pick the right database engine for the scenario — not just "use RDS for everything."

## Key Decision: Relational vs NoSQL vs In-Memory vs Specialized

| Need                     | Service         | Data Model     |
|--------------------------|-----------------|----------------|
| Traditional RDBMS        | RDS             | Relational     |
| High-perf relational     | Aurora          | Relational     |
| Key-value / document     | DynamoDB        | NoSQL          |
| Caching layer            | ElastiCache     | In-memory      |
| Data warehouse           | Redshift        | Columnar       |
| Graph relationships      | Neptune         | Graph          |
| MongoDB compatibility    | DocumentDB      | Document       |
| Time-series data         | Timestream      | Time-series    |

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [RDS](rds.md) | High | Managed relational databases |
| [Aurora](aurora.md) | High | High-performance MySQL/PostgreSQL |
| [DynamoDB](dynamodb.md) | High | Serverless NoSQL at any scale |
| [ElastiCache](elasticache.md) | Medium | Redis/Memcached caching |
| [Redshift](redshift.md) | Medium | Data warehousing & analytics |
| [Neptune](neptune.md) | Low | Graph database |
| [DocumentDB](documentdb.md) | Low | MongoDB-compatible document DB |
| [Timestream](timestream.md) | Low | IoT / time-series data |

## Exam Tips for Databases

- **RDS Multi-AZ** = high availability (synchronous replication). **Read Replicas** = performance (async replication).
- **Aurora** is the answer when they want "MySQL/PostgreSQL but faster and more resilient."
- **DynamoDB** when they want "serverless", "single-digit millisecond", or "any scale."
- **ElastiCache** for caching — Redis for complex data structures, Memcached for simple caching.
- **Redshift** for OLAP / analytics queries over large datasets.
