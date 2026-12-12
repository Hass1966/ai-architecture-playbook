# Deployment on AWS and Azure

The same logical design deploys to either cloud. Every tier runs across two availability zones, and models are reached only through private endpoints so no model call crosses the public internet.

## AWS

```mermaid
flowchart TB
    U[Underwriters] --> CF[CloudFront and WAF]
    BR[Brokers email] --> SES[SES inbound]
    subgraph REGION[AWS Region]
        subgraph VPC[VPC]
            ALB[Application Load Balancer<br/>public subnets, both zones]
            subgraph AZA[Availability zone a]
                A1[Fargate: workbench API]
                A2[Fargate: orchestrator]
                A3[Fargate: MCP tools]
                DBW[(Aurora writer, pgvector)]
                RA[(Redis primary)]
            end
            subgraph AZB[Availability zone b]
                B1[Fargate: workbench API]
                B2[Fargate: orchestrator]
                B3[Fargate: MCP tools]
                DBR[(Aurora reader, failover)]
                RB[(Redis replica)]
            end
        end
        subgraph SVC[Regional services through VPC endpoints]
            S3[(S3 raw zone, audit lock)]
            BED[Bedrock and Guardrails]
            TX[Textract]
            SM[SageMaker endpoint]
            EB[EventBridge]
            SEC[Secrets Manager, KMS]
            CW[CloudWatch, X-Ray]
        end
    end
    CF --> ALB
    ALB --> A1
    ALB --> B1
    SES --> S3
    DBW -. replicates .-> DBR
    A2 --> BED
    B2 --> BED
```

## Azure equivalent

| AWS | Azure |
| --- | --- |
| CloudFront and WAF | Front Door with WAF |
| Application Load Balancer | Application Gateway, or Container Apps ingress |
| Fargate services in two zones | Container Apps environment, zone redundant |
| Aurora PostgreSQL with pgvector | Azure Database for PostgreSQL Flexible Server, zone redundant high availability, with pgvector |
| ElastiCache for Redis | Azure Cache for Redis |
| Bedrock and Guardrails | Foundry models and Azure AI Content Safety |
| Textract | Document Intelligence |
| SageMaker endpoint | Azure Machine Learning online endpoint |
| S3 with Object Lock | Blob Storage with immutability policies |
| EventBridge | Event Grid and Service Bus |
| Secrets Manager and KMS | Key Vault |
| CloudWatch and X-Ray | Azure Monitor and Application Insights |
| VPC endpoints (PrivateLink) | Private endpoints (Private Link) |
| IAM task roles | Managed identities; Entra Agent ID for agents |

## Platform services

| Service | AWS | Azure | Python libraries |
| --- | --- | --- | --- |
| People identity | IAM Identity Center or Cognito | Entra ID | authlib, msal |
| Workload and agent identity | IAM role per service; STS token exchange | Managed identity per service; Entra Agent ID | boto3, azure-identity |
| Guardrails and personal data | Bedrock Guardrails; Comprehend PII | AI Content Safety; AI Language PII | presidio-analyzer, presidio-anonymizer |
| Tracing | CloudWatch, X-Ray through the OpenTelemetry collector | Azure Monitor, Application Insights | opentelemetry-sdk |
| Evaluation | Own harness in CI; Bedrock model evaluation | Own harness in CI; Foundry evaluations | pytest, ragas, deepeval |
| Infrastructure as code | Terraform | Terraform or Bicep | none |
| Cost per submission | Cost allocation tags and gateway token logs | Cost Management and API Management token metrics | litellm |
