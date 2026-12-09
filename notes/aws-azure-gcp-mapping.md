# AWS and Azure to Google Cloud Service Mapping

Use this reference to compare equivalent services across AWS, Azure, and Google Cloud. Names are approximate; compare features and pricing before choosing a production service.

| Area | AWS | Azure | Google Cloud | Notes |
|---|---|---|---|---|
| Compute VM | EC2 | Virtual Machines | Compute Engine | Virtual machines and custom machine types |
| Serverless containers | ECS/Fargate or Lambda | Container Apps or Functions | Cloud Run | Cloud Run is container-based serverless compute |
| Container orchestration | EKS | AKS | GKE | Managed Kubernetes in Google Cloud |
| Virtual network | VPC | Virtual Network (VNet) | Virtual Private Cloud (VPC) | GCP VPC is global; subnets are regional |
| DNS | Route 53 | Azure DNS | Cloud DNS | Managed authoritative DNS |
| Load balancing | Elastic Load Balancing | Azure Load Balancer/Application Gateway | Cloud Load Balancing | Cross-region and global options |
| Object storage | S3 | Blob Storage | Cloud Storage | Object storage for files and media |
| Block storage | EBS | Managed Disks | Persistent Disk | Block storage attached to VMs |
| File storage | EFS | Azure Files | Filestore | Managed network file storage |
| Identity | IAM | Microsoft Entra ID / RBAC | Cloud IAM | Principal, role, and resource hierarchy differ |
| Secrets | Secrets Manager / Parameter Store | Key Vault | Secret Manager | Store and reference application secrets securely |
| Managed relational SQL | RDS / Aurora | Azure SQL / PostgreSQL/MySQL | Cloud SQL | Managed MySQL, PostgreSQL, and SQL Server |
| Distributed SQL | Aurora, DynamoDB | Cosmos DB / Azure SQL | Cloud Spanner / Firestore / Bigtable | Choose based on consistency, scale, and data model |
| NoSQL document | DynamoDB | Cosmos DB | Firestore | Firestore provides document-oriented data |
| Wide-column NoSQL | DynamoDB | Cosmos DB | Bigtable | Bigtable is designed for high-throughput analytics workloads |
| Data warehouse | Redshift | Synapse | BigQuery | Serverless analytical data warehouse |
| Messaging | SQS/SNS | Service Bus/Event Grid | Pub/Sub | Pub/Sub is a managed event messaging service |
| Streaming | Kinesis | Event Hubs | Pub/Sub / Dataflow | Pub/Sub for messaging; Dataflow for stream processing |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring | Metrics, dashboards, alerts, and uptime checks |
| Logging | CloudWatch Logs | Azure Monitor Logs | Cloud Logging | Centralized logs and audit records |
| Tracing | X-Ray | Application Insights | Cloud Trace | Distributed request tracing |
| Container registry | ECR | Container Registry/ACR | Artifact Registry | Store container images and other artifacts |
| Service mesh | App Mesh | Azure Service Mesh | Cloud Service Mesh | Managed Istio-based service mesh options |
| Serverless functions | Lambda | Azure Functions | Cloud Functions | Event-driven functions |
| CI/CD | CodePipeline | Azure Pipelines | Cloud Build | Build, test, and deploy automation |
| Infrastructure as code | CloudFormation | ARM/Bicep | Deployment Manager / Terraform | Terraform is commonly used across providers |
| Key management | AWS KMS | Azure Key Vault | Cloud KMS | Encryption key lifecycle management |
| CDN | CloudFront | Azure CDN/Front Door | Cloud CDN | Cache content at edge locations |
| Private connectivity | Direct Connect | ExpressRoute | Cloud Interconnect | Private hybrid network connectivity |
| VPN | AWS VPN | Azure VPN Gateway | Cloud VPN | IPsec VPN connectivity |
| Cost management | AWS Cost Explorer/Budgets | Cost Management/Budgets | Cloud Billing / Cost Management | Track budgets and usage costs |

## Kubernetes Mapping

| AWS | Azure | Google Cloud |
|---|---|---|
| EKS | AKS | GKE |
| ECR | ACR | Artifact Registry |
| ALB Ingress Controller | Application Gateway Ingress Controller | GKE Ingress / Gateway |
| IAM roles for service accounts | Workload Identity | Workload Identity Federation / GKE Workload Identity |
| Amazon VPC CNI | Azure CNI | GKE networking / Cilium Data Plane V2 |
| EKS Add-ons | AKS add-ons | GKE Marketplace / Config Sync / Config Connector |

## Important Differences

- Google Cloud resource organization is typically hierarchy-based: organization, folder, project, and resources.
- GCP VPC networks are global, while subnets belong to regions.
- IAM policies can be attached at organization, folder, project, and supported resource levels.
- Project IDs, service accounts, and API enablement are central parts of GCP resource access and deployment.
- GCP service names are not always exact equivalents. Validate networking, performance, availability, compliance, and pricing requirements for each workload.
