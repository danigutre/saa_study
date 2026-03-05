---
service: "Amazon QuickSight"
service_code: "quicksight"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/quicksight/"
exam_weight: "low"
---

# Amazon QuickSight

## Overview
Amazon QuickSight is a serverless, cloud-native business intelligence (BI) service. It creates interactive dashboards, visualizations, and reports from various data sources.

## Exam Relevance
- BI and visualization tool.
- SPICE (in-memory engine).
- Data source integration.

## Key Features
- **SPICE**: Super-fast, Parallel, In-memory Calculation Engine. Caches data for fast queries.
- **Data sources**: Athena, S3, RDS, Redshift, DynamoDB, OpenSearch, on-prem databases.
- **ML Insights**: Anomaly detection, forecasting, auto-narratives.
- **Row-Level Security (RLS)**: Control data access per user.
- **Embedding**: Embed dashboards in applications.
- **Paginated reports**: Pixel-perfect, printable reports.

## Pros
- Serverless — no infrastructure.
- SPICE provides fast, cached query results.
- ML-powered insights.
- Per-session pricing (readers).

## Cons
- Limited customization vs third-party BI tools.
- SPICE has capacity limits.
- Learning curve for advanced features.

## Pricing Model
- **Authors**: $24/month (annual) or $34/month (monthly).
- **Readers**: $0.30/session (max $5/month per reader).
- **SPICE**: $0.25/GB/month (included capacity varies by edition).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Athena | Query S3 data for visualization |
| Redshift | Dashboards on data warehouse |
| S3 | Direct data source |
| RDS/Aurora | Database visualization |

## Exam Tips
- **"Dashboard" or "visualization" or "BI"** = QuickSight.
- **SPICE** = in-memory cache for fast performance.
- **Per-session pricing** for readers is cost-effective for dashboards.
- Know that QuickSight integrates with Athena/Redshift/S3 for analytics pipelines.
