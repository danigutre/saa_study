---
service: "Amazon EC2 Auto Scaling"
service_code: "auto-scaling"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/autoscaling/"
exam_weight: "high"
---

# Amazon EC2 Auto Scaling

## Overview
EC2 Auto Scaling automatically adjusts the number of EC2 instances in response to demand. It uses Auto Scaling Groups (ASGs) with launch templates to define instance configuration and scaling policies. Auto Scaling is critical for HA and cost optimization.

## Exam Relevance
- Core to almost every resilient/high-performing architecture question.
- Scaling policies, health checks, and lifecycle hooks are common topics.
- Often combined with ELB and CloudWatch.

## Key Features
- **Launch Templates** (preferred over Launch Configurations): Define AMI, instance type, key pair, security groups, user data.
- **Scaling Policies**:
  - **Target Tracking**: Maintain a metric at a target value (e.g., CPU at 50%).
  - **Step Scaling**: Increase/decrease by X based on CloudWatch alarm thresholds.
  - **Simple Scaling**: Single adjustment after a cooldown period.
  - **Scheduled Scaling**: Scale at specific times (e.g., peak hours).
  - **Predictive Scaling**: ML-based forecasting.
- **Health Checks**: EC2 (default) or ELB health checks.
- **Lifecycle Hooks**: Pause instances in Pending or Terminating state for custom actions.
- **Warm Pools**: Pre-initialized stopped instances for faster scale-out.
- **Instance Refresh**: Rolling update of instances (e.g., new AMI deployment).
- **Mixed Instances Policy**: Combine On-Demand and Spot in the same ASG.

## Pros
- Automates capacity management — no manual intervention.
- Improves availability by replacing unhealthy instances.
- Reduces costs by scaling in during low demand.
- Integrates natively with ELB for traffic distribution.

## Cons
- Scaling latency: New instances need time to launch and pass health checks.
- Requires careful tuning of cooldown periods and thresholds.
- Not instant — cold start time for EC2 instances.

## Pricing Model
- **No additional charge** for Auto Scaling itself.
- You pay for the EC2 instances and resources that Auto Scaling launches.

## Throughput & Limits
- ASG size: 0 to thousands of instances.
- Default: 200 ASGs per region (soft limit).
- Cooldown period default: 300 seconds.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ELB | Register/deregister instances from target groups |
| CloudWatch | Metrics trigger scaling policies |
| EC2 | Underlying instances managed by ASG |
| SNS | Notifications on scaling events |
| Launch Templates | Instance configuration blueprint |
| Lifecycle Hooks + Lambda | Custom actions during scale-in/out |

## Exam Tips
- **Target Tracking** is the simplest and most commonly recommended policy.
- **Desired capacity** = how many instances ASG tries to maintain. **Min** = floor. **Max** = ceiling.
- **ELB health checks** are more thorough than EC2 health checks — use them for web applications.
- **Lifecycle hooks** allow you to install software, pull data, or register with external systems before the instance starts serving traffic.
- **Warm Pools** reduce scale-out time by keeping stopped instances ready.
- **Mixed Instances Policy** + Spot = cost savings with resilience (if one instance pool is unavailable, ASG tries another).
- **Instance Refresh** = rolling update to deploy new AMI across the ASG.
- **Scaling cooldown** prevents rapid scale-in/scale-out oscillation.
- **Predictive scaling** uses ML to forecast traffic — good for predictable patterns.
