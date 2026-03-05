---
service: "AWS Migration Hub"
service_code: "migration-hub"
category: "Migration & Transfer"
aws_url: "https://docs.aws.amazon.com/migrationhub/"
exam_weight: "low"
---

# AWS Migration Hub

## Overview
AWS Migration Hub provides a single place to track the progress of application migrations across multiple AWS tools and partner solutions. It integrates with Application Discovery Service, DMS, Server Migration Service, and others.

## Exam Relevance
- Central migration tracking dashboard.
- Application Discovery Service.
- Migration strategies (6 R's).

## Key Features
- **Migration tracking**: Single pane of glass for all migration activity.
- **Application Discovery Service**: Discover on-premises servers, dependencies, and performance.
  - **Agentless (Connector)**: VM inventory and performance (VMware only).
  - **Agent-based**: Detailed OS-level data, processes, network connections.
- **Migration strategies (6 R's)**: Rehost, Replatform, Refactor, Repurchase, Retire, Retain.
- **Server Migration Service (SMS)**: Incremental replication of on-premises VMs as AMIs.
- **Application Migration Service (MGN)**: Lift-and-shift rehosting — replicate servers to EC2.

## Pros
- Centralized view of all migration activities.
- Discovery service maps server dependencies.
- Supports many migration tools.

## Cons
- Dashboard only — doesn't perform migrations.
- Discovery agents require installation on each server.
- SMS is being replaced by MGN.

## Pricing Model
- **Migration Hub**: Free.
- **Application Discovery Service**: Free.
- **MGN**: Free for 2,160 hours (90 days) per server, then standard EC2 pricing.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| DMS | Database migration tracking |
| MGN | Server migration (lift-and-shift) |
| CloudFormation | Infrastructure deployment post-migration |

## Exam Tips
- **"Track migration progress"** = Migration Hub.
- **"Discover on-premises servers"** = Application Discovery Service.
- **6 R's of migration**: Rehost (lift-and-shift), Replatform (lift-tinker-shift), Refactor (re-architect), Repurchase (move to SaaS), Retire (decommission), Retain (keep on-prem).
- **MGN (Application Migration Service)** = primary rehosting tool (replaces SMS).
- Discovery: **Agentless** = quick inventory. **Agent-based** = deep dependency mapping.
