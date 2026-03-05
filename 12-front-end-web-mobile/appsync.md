---
service: "AWS AppSync"
service_code: "appsync"
category: "Front-End & Web/Mobile"
aws_url: "https://docs.aws.amazon.com/appsync/"
exam_weight: "low"
---

# AWS AppSync

## Overview
AWS AppSync is a fully managed GraphQL API service. It connects applications to data sources like DynamoDB, Lambda, HTTP APIs, and RDS. It supports real-time subscriptions and offline data synchronization.

## Exam Relevance
- GraphQL API service.
- Real-time data with subscriptions.
- Offline sync for mobile apps.

## Key Features
- **GraphQL**: Strongly typed API with query, mutation, and subscription operations.
- **Resolvers**: Map GraphQL operations to data sources (DynamoDB, Lambda, HTTP, RDS, OpenSearch).
- **Real-time subscriptions**: WebSocket-based live updates.
- **Offline support**: Automatic sync when reconnected (Amplify client).
- **Caching**: Server-side caching with TTL.
- **Authorization**: API key, Cognito, IAM, OIDC, Lambda.

## Pros
- Fully managed GraphQL.
- Real-time subscriptions.
- Offline sync for mobile.
- Multiple authorization modes.

## Cons
- GraphQL learning curve.
- Not suitable for non-GraphQL use cases (use API Gateway for REST).
- Resolver configuration can be complex.

## Pricing Model
- **Query/Mutation**: $4 per million.
- **Real-time updates**: $2 per million connection-minutes, $0.08 per million messages.
- **Caching**: Per cache instance hour.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| DynamoDB | Primary NoSQL data source |
| Lambda | Custom resolver logic |
| Cognito | User authentication |
| Amplify | Client-side framework integration |

## Exam Tips
- **"GraphQL"** = AppSync. **"REST"** = API Gateway.
- **Real-time subscriptions** = AppSync WebSocket-based push.
- **Offline sync** for mobile apps = AppSync + Amplify.
- Know that AppSync connects to DynamoDB, Lambda, HTTP, and RDS as data sources.
