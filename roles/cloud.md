# Cloud Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> AWS, GCP, Azure — architecture, IAM, serverless, networking, and cost optimization.

---

## Interview rounds

| Round | Topics |
|-------|--------|
| Cloud fundamentals | IaaS, PaaS, SaaS, shared responsibility |
| Architecture design | Multi-tier, serverless, microservices |
| IAM & security | Policies, roles, encryption |
| Networking | VPC, subnets, load balancers |
| Services deep dive | Compute, storage, database, messaging |
| Cost & reliability | Well-Architected Framework |
| Behavioral | [Behavioral](../behavioral/README.md) |

---

## Cloud fundamentals (20 questions)

| # | Question |
|---|----------|
| 1 | Shared responsibility model |
| 2 | IaaS vs PaaS vs SaaS examples |
| 3 | Regions vs availability zones |
| 4 | Multi-region vs multi-AZ |
| 5 | Cloud deployment models: public, private, hybrid |
| 6 | CAP theorem in cloud context |
| 7 | Horizontal vs vertical scaling in cloud |
| 8 | Auto-scaling strategies |
| 9 | Reserved vs spot vs on-demand instances |
| 10 | Cloud cost optimization techniques |
| 11 | Tagging strategy for resources |
| 12 | Cloud migration strategies (6 R's) |
| 13 | Vendor lock-in mitigation |
| 14 | Cloud-native vs cloud-enabled |
| 15 | Infrastructure as Code benefits |
| 16 | Immutable infrastructure |
| 17 | Disaster recovery in cloud |
| 18 | Compliance: SOC2, HIPAA, GDPR |
| 19 | Cloud Well-Architected pillars |
| 20 | FinOps principles |

---

## AWS (40 questions)

| # | Question |
|---|----------|
| 1 | EC2 instance types and selection |
| 2 | VPC, subnets, route tables |
| 3 | Security groups vs NACLs |
| 4 | IAM users, roles, policies |
| 5 | S3 storage classes |
| 6 | S3 versioning and lifecycle |
| 7 | RDS vs Aurora vs DynamoDB |
| 8 | Lambda — use cases and limits |
| 9 | API Gateway + Lambda pattern |
| 10 | SQS vs SNS vs EventBridge |
| 11 | ECS vs EKS vs Fargate |
| 12 | CloudFront CDN |
| 13 | Route 53 routing policies |
| 14 | ELB types: ALB, NLB, CLB |
| 15 | CloudWatch metrics and alarms |
| 16 | CloudTrail vs Config |
| 17 | KMS encryption |
| 18 | Secrets Manager vs Parameter Store |
| 19 | Step Functions |
| 20 | Kinesis data streams |
| 21 | Redshift vs Athena |
| 22 | Glue ETL |
| 23 | Elasticache: Redis vs Memcached |
| 24 | NAT Gateway vs NAT Instance |
| 25 | VPC peering vs Transit Gateway |
| 26 | AWS Organizations and SCPs |
| 27 | Cross-account access |
| 28 | S3 presigned URLs |
| 29 | Lambda cold starts |
| 30 | DynamoDB partition keys |
| 31 | DynamoDB GSI vs LSI |
| 32 | Auto Scaling Groups |
| 33 | Launch templates |
| 34 | AWS WAF |
| 35 | Shield Standard vs Advanced |
| 36 | Backup and DR with AWS |
| 37 | Multi-account strategy |
| 38 | Cost Explorer analysis |
| 39 | Design a 3-tier web app on AWS |
| 40 | Design serverless API on AWS |

---

## GCP (20 questions)

| # | Question |
|---|----------|
| 1 | Compute Engine vs GKE vs Cloud Run |
| 2 | VPC networking in GCP |
| 3 | Cloud Storage classes |
| 4 | BigQuery architecture |
| 5 | Cloud Functions vs Cloud Run |
| 6 | Pub/Sub messaging |
| 7 | Cloud IAM roles |
| 8 | Cloud Load Balancing types |
| 9 | Cloud CDN |
| 10 | Cloud SQL vs Spanner vs Firestore |
| 11 | Dataflow for streaming |
| 12 | Cloud Monitoring and Logging |
| 13 | Anthos overview |
| 14 | GCP pricing model |
| 15 | Shared VPC |
| 16 | Cloud Armor |
| 17 | Identity-Aware Proxy |
| 18 | Cloud Build CI/CD |
| 19 | Vertex AI overview |
| 20 | Design data pipeline on GCP |

---

## Azure (15 questions)

| # | Question |
|---|----------|
| 1 | Virtual Machines vs App Service vs AKS |
| 2 | Azure Virtual Network |
| 3 | Azure Blob Storage tiers |
| 4 | Azure Active Directory |
| 5 | Azure Functions |
| 6 | Cosmos DB consistency levels |
| 7 | Azure Service Bus |
| 8 | Azure Monitor |
| 9 | ARM templates / Bicep |
| 10 | Azure DevOps pipelines |
| 11 | Azure Front Door |
| 12 | Key Vault |
| 13 | Azure Policy |
| 14 | Landing zones |
| 15 | Hybrid cloud with Azure Arc |

---

## Architecture scenarios (10 designs)

| # | Scenario | Key services |
|---|----------|--------------|
| 1 | Static website hosting | S3 + CloudFront |
| 2 | Serverless REST API | API GW + Lambda + DynamoDB |
| 3 | Microservices on K8s | EKS/GKE + ALB + RDS |
| 4 | Data lake | S3 + Glue + Athena |
| 5 | Real-time analytics | Kinesis + Lambda + Redshift |
| 6 | Multi-region failover | Route 53 + RDS Multi-AZ |
| 7 | CI/CD pipeline | CodePipeline + CodeBuild |
| 8 | Hybrid cloud VPN | Direct Connect + VPN |
| 9 | ML training pipeline | SageMaker / Vertex AI |
| 10 | Cost-optimized batch processing | Spot instances + SQS |

---

## Best resources

| Resource | Link |
|----------|------|
| AWS Well-Architected | [aws.amazon.com/architecture/well-architected](https://aws.amazon.com/architecture/well-architected/) |
| DevOps/SRE guide | [devops-sre.md](./devops-sre.md) |
| System Design | [system-design/](../system-design/README.md) |
| AWS Skill Builder | [skillbuilder.aws](https://skillbuilder.aws/) |
