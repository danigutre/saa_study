---
service: "Amazon API Gateway"
service_code: "api-gateway"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/apigateway/"
exam_weight: "medium"
---

# Amazon API Gateway

## Overview
Amazon API Gateway is a fully managed service for creating, publishing, securing, and monitoring REST, HTTP, and WebSocket APIs. It acts as the "front door" for applications to access backend services like Lambda, EC2, or any HTTP endpoint.

## Exam Relevance
- Serverless API patterns (API Gateway + Lambda).
- API types: REST vs HTTP API vs WebSocket.
- Caching, throttling, authorization, and stages.

## Key Features
- **REST API**: Full-featured (caching, WAF, resource policies, usage plans).
- **HTTP API**: Simpler, cheaper, faster. Good for most use cases.
- **WebSocket API**: Real-time two-way communication.
- **Authorization**: IAM, Lambda Authorizer, Cognito User Pools.
- **Caching**: Reduce backend calls with configurable TTL.
- **Throttling**: Per-stage, per-method rate limits. Default: 10,000 RPS.
- **Usage Plans & API Keys**: Monetize APIs, enforce quotas.
- **Stages**: Deploy to dev, staging, prod independently.
- **Custom Domain Names**: Map to your domain with ACM certificates.
- **Direct integration**: Connect to AWS services without Lambda (e.g., DynamoDB, SQS, Step Functions).

## Pros
- Fully managed — no infrastructure to maintain.
- Pay-per-request pricing.
- Rich security features (IAM, Cognito, Lambda Authorizer).
- Native Lambda and AWS service integration.

## Cons
- 29-second timeout for REST/HTTP API (hard limit).
- REST API can be expensive at high volume (HTTP API is cheaper).
- Cold starts if backend is Lambda.
- Complex configuration for advanced use cases.

## Pricing Model
- **REST API**: Per million API calls + data transfer + cache.
- **HTTP API**: Per million API calls (cheaper — ~70% less than REST).
- **WebSocket API**: Per million messages + connection minutes.
- **Caching**: Per hour per cache size.
- Free tier: 1 million REST calls/month for 12 months.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Default throttle | 10,000 RPS per region |
| Burst limit | 5,000 concurrent requests |
| Integration timeout | 29 seconds (hard limit) |
| Payload size | 10 MB (REST) / 10 MB (HTTP) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | Primary serverless compute backend |
| DynamoDB | Direct proxy integration (no Lambda) |
| SQS | Direct integration for async processing |
| Cognito | User authentication for APIs |
| WAF | Protect REST APIs from attacks |
| CloudWatch | API metrics, logging, and tracing |
| ACM | Custom domain HTTPS |
| CloudFront | API caching at the edge |

## Exam Tips
- **REST API** = full features, more expensive. **HTTP API** = simple, cheap, faster.
- **29-second hard timeout**: If backend processing takes longer, use async pattern (SQS/Step Functions).
- **Lambda Authorizer** = custom auth logic. **Cognito** = managed user authentication.
- **Caching** on API Gateway reduces Lambda invocations and backend load.
- **Usage Plans + API Keys** for third-party API consumption and rate limiting.
- **Stage variables** = environment-specific configuration (like env vars for API Gateway).
- **Direct service integration** skips Lambda when you just need a simple proxy to DynamoDB/SQS.
