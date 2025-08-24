# AWS Architecture Flowchart

```mermaid
flowchart TD
    subgraph User [User Device]
        U[Browser]
    end

    subgraph AWS [AWS Cloud - Primary Region]
        U --> CF[CloudFront<br>CDN & SSL]

        subgraph Serverless [Serverless Components]
            S3[Amazon S3<br>User Uploads]
            SQS[Amazon SQS<br>Background Tasks]
            Lambdas[Lambda Functions<br>Process Tasks]
        end

        subgraph Compute [Compute Layer]
            ECS[ECS Fargate<br>Django API]
            Next[ECS Fargate<br>Next.js App]
        end

        subgraph Data [Data Layer]
            RDS[RDS PostgreSQL<br>Multi-AZ]
            Elasti[ElastiCache<br>Redis]
        end

        CF --> S3
        CF --> Next

        Next --> ECS
        ECS --> RDS
        ECS --> Elasti
        ECS --> S3
        ECS --> SQS

        SQS --> Lambdas
        Lambdas --> SES[Amazon SES<br>Send Emails]
        Lambdas --> ECS
    end

    User -.-> |Background processing| SQS
