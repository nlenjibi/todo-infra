# Architecture Diagram

```mermaid
flowchart TB
    subgraph Internet["Internet"]
        User(["User"])
        GH(["GitHub"])
    end

    subgraph AWS["AWS Cloud (eu-west-1)"]

        subgraph CICD["CI/CD Pipeline"]
            GHA["GitHub Actions\n(OIDC Auth)"]
            ECR["Amazon ECR\nbem15-java-app"]
            EB["EventBridge\nECR push rule"]
            CP["CodePipeline"]
            CD["CodeDeploy\nBlue/Green"]
        end

        subgraph VPC["VPC  10.0.0.0/16"]

            subgraph PubA["Public Subnet AZ-a  10.0.1.0/24"]
                NAT["NAT Gateway"]
            end
            subgraph PubB["Public Subnet AZ-b  10.0.2.0/24"]
                ALB["Application\nLoad Balancer\n:80 prod  :9090 test"]
            end

            subgraph EcsA["ECS Private Subnet AZ-a  10.0.3.0/24"]
                ECSA["ECS Fargate\nTask (Blue)"]
            end
            subgraph EcsB["ECS Private Subnet AZ-b  10.0.4.0/24"]
                ECSB["ECS Fargate\nTask (Green)"]
            end

            subgraph RdsA["RDS Private Subnet AZ-a  10.0.5.0/24"]
                PROXY["RDS Proxy\n(PostgreSQL)"]
            end
            subgraph RdsB["RDS Private Subnet AZ-b  10.0.6.0/24"]
                RDS[("RDS PostgreSQL\ndb.t3.micro")]
            end

            subgraph RedisA["Redis Private Subnet AZ-a  10.0.7.0/24"]
                REDIS[("ElastiCache\nRedis 7.1")]
            end
            subgraph RedisB["Redis Private Subnet AZ-b  10.0.8.0/24"]
                REDIS2["Redis\nStandby"]
            end

            subgraph Endpoints["VPC Endpoints (private)"]
                EP_ECR["ECR API\nECR DKR"]
                EP_S3["S3 Gateway"]
                EP_CW["CloudWatch\nLogs"]
            end

        end

        SM["Secrets Manager\nDB credentials"]
        CW["CloudWatch Logs\n/ecs/prod-bem15"]
        S3ART["S3 Artifacts\nBucket"]
        S3IMG["S3 Images\nBucket"]
        CF["CloudFront\nDistribution"]
    end

    %% User traffic
    User -->|"HTTPS"| ALB
    ALB -->|":8080"| ECSA
    ALB -->|":8080"| ECSB

    %% CI/CD flow
    GH -->|"git push"| GHA
    GHA -->|"docker push\n(OIDC)"| ECR
    GHA -->|"deploy-artifacts.zip"| S3ART
    ECR -->|"image push event"| EB
    EB -->|"trigger"| CP
    CP -->|"source: S3"| S3ART
    CP -->|"deploy stage"| CD
    CD -->|"blue/green swap"| ALB

    %% App → backend
    ECSA -->|"port 5432"| PROXY
    ECSB -->|"port 5432"| PROXY
    PROXY --> RDS
    ECSA -->|"port 6379"| REDIS
    ECSB -->|"port 6379"| REDIS

    %% Secrets & Logs
    ECSA -.->|"get secret"| SM
    ECSA -.->|"logs"| EP_CW
    EP_CW --> CW

    %% ECR pull via endpoint
    ECSA -.->|"pull image"| EP_ECR
    EP_ECR -.-> ECR
    EP_ECR -.-> EP_S3

    %% Static assets
    ECSA -->|"PutObject"| S3IMG
    User -->|"HTTPS"| CF
    CF --> S3IMG

    %% Outbound via NAT
    ECSA -.->|"egress"| NAT
```

## Subnet Layout

| Tier | AZ-a | AZ-b | Purpose |
|------|------|------|---------|
| Public | 10.0.1.0/24 | 10.0.2.0/24 | ALB, NAT Gateway |
| ECS Private | 10.0.3.0/24 | 10.0.4.0/24 | Fargate tasks |
| RDS Private | 10.0.5.0/24 | 10.0.6.0/24 | RDS Proxy + PostgreSQL |
| Redis Private | 10.0.7.0/24 | 10.0.8.0/24 | ElastiCache Redis |

## Security Group Rules

| SG | Inbound | From |
|----|---------|------|
| ALB SG | 80, 9090 | 0.0.0.0/0 |
| ECS SG | 8080 | ALB SG only |
| RDS Proxy SG | 5432 | ECS SG only |
| RDS SG | 5432 | RDS Proxy SG only |
| Redis SG | 6379 | ECS SG only |
| VPC Endpoint SG | 443 | ECS SG only |

## Deployment Pipeline Flow

```
git push main
  └─► GitHub Actions (OIDC → AWS)
        ├─► mvn verify
        ├─► docker build & push → ECR (:prod-<sha>, :prod-latest)
        └─► upload deploy-artifacts.zip → S3

ECR push ──► EventBridge rule
               └─► CodePipeline
                     ├─► Source: deploy-artifacts.zip from S3
                     └─► Deploy: CodeDeploy (Blue/Green)
                           ├─► Register new task definition
                           ├─► Launch Green tasks
                           ├─► Health check via :9090 test listener
                           ├─► Shift traffic :80 Blue → Green
                           └─► Terminate Blue tasks (after 10 min)
```
