---
service: "AWS Lake Formation"
service_code: "lake-formation"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/lake-formation/"
exam_weight: "low"
---

# AWS Lake Formation

## Overview
AWS Lake Formation simplifies building, securing, and managing data lakes on S3. It provides centralized governance and fine-grained access control (column-level and row-level) over data stored in S3.

## Exam Relevance
- Data lake governance and security.
- Fine-grained access control.
- Cross-account data sharing.

## Key Features
- **Blueprints**: Automate data ingestion from RDS, CloudTrail, etc.
- **Fine-grained access control**: Table, column, row, and cell-level permissions.
- **Built on Glue Data Catalog**: Uses and extends Glue's catalog.
- **Cross-account sharing**: Share data across AWS accounts.
- **Tag-based access control (LF-Tags)**: Attribute-based access at scale.

## Pros
- Centralized security for data lake.
- Fine-grained permissions (column/row/cell level).
- Simplifies multi-account data sharing.
- Built on existing Glue infrastructure.

## Cons
- Adds complexity layer on top of Glue.
- Migration from existing Glue permissions can be involved.
- Learning curve for LF-Tags.

## Pricing Model
- **Free** for governance features.
- Pay for underlying Glue, S3, and compute services.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Glue | Built on Glue Data Catalog |
| S3 | Data lake storage |
| Athena | Query with fine-grained permissions |
| Redshift Spectrum | Query with fine-grained permissions |
| EMR | Process data with Lake Formation permissions |

## Exam Tips
- **"Data lake security" or "column-level access"** = Lake Formation.
- **"Cross-account data sharing"** = Lake Formation.
- Lake Formation **extends** Glue Data Catalog with fine-grained permissions.
- For the exam: Lake Formation = governance layer, not a storage service.
