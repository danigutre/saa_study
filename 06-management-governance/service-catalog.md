---
service: "AWS Service Catalog"
service_code: "service-catalog"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/servicecatalog/"
exam_weight: "low"
---

# AWS Service Catalog

## Overview
AWS Service Catalog lets you create and manage curated catalogs of approved IT products (CloudFormation templates) that users can deploy with self-service. It provides governance while enabling user autonomy.

## Exam Relevance
- Governance + self-service for approved products.
- Restrict what users can deploy while still enabling them.

## Key Features
- Products defined as CloudFormation templates.
- Portfolios group products and control access.
- Launch constraints define the IAM role used for provisioning.
- TagOptions for consistent resource tagging.
- Sharing portfolios across accounts.

## Pros
- Standardized, compliant deployments.
- Self-service for end users with guardrails.
- Version control for products.

## Cons
- Setup effort to define products and portfolios.
- Limited to CloudFormation templates.
- Underused in smaller organizations.

## Pricing Model
- **Free** to use (pay for underlying resources).
- API call charges for provisioned products.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CloudFormation | Products are CF templates |
| IAM | Launch constraints and portfolio access |
| Organizations | Share portfolios across accounts |
| Control Tower | Account Factory uses Service Catalog |

## Exam Tips
- **"Approved IT products"** or **"self-service with governance"** = Service Catalog.
- Users can launch products without needing CloudFormation or IAM expertise.
- **Launch constraints** ensure products are created with a specific IAM role (not the user's role).
