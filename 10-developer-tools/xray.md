---
service: "AWS X-Ray"
service_code: "xray"
category: "Developer Tools"
aws_url: "https://docs.aws.amazon.com/xray/"
exam_weight: "low"
---

# AWS X-Ray

## Overview
AWS X-Ray provides distributed tracing for applications. It helps analyze and debug microservices architectures by tracing requests as they travel through different components (Lambda, API Gateway, ECS, EC2, etc.).

## Exam Relevance
- Distributed tracing and debugging.
- Service map visualization.
- Latency analysis across microservices.

## Key Features
- **Service Map**: Visual graph of interconnected services and request flows.
- **Traces**: End-to-end view of a request across services.
- **Segments/Subsegments**: Track individual service processing.
- **Annotations**: Indexed metadata for filtering traces.
- **Groups**: Filter traces by annotations or URL.
- **Sampling**: Control how many requests are traced (reduce cost).
- **Integration**: Lambda, API Gateway, ECS, ELB, SNS, SQS.

## Pros
- Visual service map of entire application.
- Pinpoint latency bottlenecks.
- Deep AWS service integration.
- Sampling reduces cost.

## Cons
- Requires X-Ray SDK or daemon in your code.
- Sampling may miss infrequent issues.
- Additional overhead in request processing.

## Pricing Model
- **Free tier**: 100,000 traces recorded/month, 1M traces scanned/month.
- **Traces recorded**: $5 per million.
- **Traces retrieved/scanned**: $0.50 per million.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | Built-in tracing (enable in config) |
| API Gateway | Automatic trace ID propagation |
| ECS/EKS | Trace containerized services |
| CloudWatch | Correlated metrics and traces |
| SNS/SQS | Trace across messaging services |

## Exam Tips
- **"Distributed tracing" or "debug microservices" or "latency analysis"** = X-Ray.
- Lambda has **built-in X-Ray support** (just enable active tracing).
- X-Ray **service map** shows dependencies and latency between services.
- **Sampling rules** = don't trace every request (save cost, reduce noise).
