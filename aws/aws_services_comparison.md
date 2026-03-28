# AWS ↔ Azure Services Comparison
## Multi-Cloud Reference Guide | AWS Cloud Practitioner + Azure Fundamentals

---

## Compute

| AWS | Azure | Notes |
|---|---|---|
| EC2 | Azure Virtual Machines | IaaS VMs. AWS uses instance types (t3.medium); Azure uses VM sizes (Standard_D2s_v3). |
| Lambda | Azure Functions | Event-driven serverless compute. Both support Python, Node.js, Java. Azure has Durable Functions for stateful workflows. |
| Elastic Beanstalk | Azure App Service | PaaS application hosting. Azure App Service Plan maps to Elastic Beanstalk environments. |
| ECS | Azure Container Instances (ACI) | Managed container runtime. ACI is simpler; ECS Fargate has more networking control. |
| EKS | Azure Kubernetes Service (AKS) | Managed Kubernetes. Both are CNCF-compliant. AKS integrates deeply with Azure AD for RBAC. |
| Auto Scaling | Azure VM Scale Sets | Auto scaling groups of VMs. Azure VMSS supports spot/preemptible instances. |
| AWS Batch | Azure Batch | Managed batch compute for HPC and parallel workloads. |
| Lightsail | Azure App Service (Basic) | Simple, low-cost hosting for small workloads. |

---

## Storage

| AWS | Azure | Notes |
|---|---|---|
| S3 | Azure Blob Storage | Object storage. AWS uses Buckets; Azure uses Containers within Storage Accounts. Both support tiering (hot/cool/archive). |
| EBS | Azure Managed Disks | Block storage for VMs. Azure has Premium SSD, Standard SSD, and Ultra Disk options. |
| EFS | Azure Files | Managed NFS/SMB file shares. Azure Files supports Azure AD authentication. |
| S3 Glacier | Azure Archive Storage | Long-term cold storage. Azure Archive is a tier within Blob Storage. |
| AWS Backup | Azure Backup | Centralized backup management across services. |
| Storage Gateway | Azure StorSimple | Hybrid cloud storage gateway for on-premises integration. |

---

## Databases

| AWS | Azure | Notes |
|---|---|---|
| RDS (MySQL/PostgreSQL) | Azure Database for MySQL/PostgreSQL | Managed relational DBs. Azure offers Flexible Server as the current generation. |
| RDS for SQL Server | Azure SQL Database | Managed SQL Server. Azure SQL offers serverless and hyperscale tiers. |
| Aurora | Azure SQL Hyperscale | High-performance managed relational DB. Aurora is MySQL/PostgreSQL-compatible. |
| DynamoDB | Azure Cosmos DB | NoSQL key-value / document DB. Cosmos DB additionally supports MongoDB, Cassandra, Gremlin, and Table APIs. |
| ElastiCache | Azure Cache for Redis | Managed Redis (and Memcached on AWS). |
| Redshift | Azure Synapse Analytics | Cloud data warehouse. Synapse integrates Spark, SQL Pools, and Data Factory in one workspace. |
| Athena | Azure Synapse Serverless SQL | Serverless query over data lake files (S3/ADLS). Pay per query. |
| DocumentDB | Azure Cosmos DB (Mongo API) | Managed MongoDB-compatible NoSQL. |
| Neptune | Azure Cosmos DB (Gremlin API) | Managed graph database. |

---

## AI & Machine Learning

| AWS | Azure | Notes |
|---|---|---|
| SageMaker | Azure Machine Learning | End-to-end ML platform. Azure ML supports MLflow natively; SageMaker uses Experiments. |
| Rekognition | Azure Computer Vision | Image and video analysis. Azure supports OCR, spatial analysis, and custom Vision models. |
| Comprehend | Azure Language Service | NLP — sentiment, NER, key phrases, language detection. |
| Transcribe | Azure Speech to Text | Speech recognition. Azure supports speaker diarization and real-time streaming. |
| Polly | Azure Text to Speech | Neural TTS voices. Azure Neural TTS supports custom voice training. |
| Lex | Azure Bot Service + CLU | Conversational AI / chatbot builder. Azure uses Conversational Language Understanding (CLU). |
| Bedrock | Azure OpenAI Service | Managed access to foundation models. Bedrock supports Anthropic Claude, Meta Llama, etc.; Azure OpenAI hosts GPT-4, DALL-E. |
| Textract | Azure Document Intelligence | Document OCR and form data extraction. |
| Personalize | Azure Personalizer | Reinforcement learning-based recommendation service. |

---

## Networking

| AWS | Azure | Notes |
|---|---|---|
| VPC | Azure Virtual Network (VNet) | Isolated virtual network. AWS uses Availability Zones; Azure uses Availability Zones within Regions. |
| Route 53 | Azure DNS + Azure Traffic Manager | DNS service. Traffic Manager adds global load balancing and failover. |
| CloudFront | Azure CDN | Content Delivery Network. Azure CDN has multiple provider options (Microsoft, Akamai, Verizon). |
| Elastic Load Balancer | Azure Load Balancer + Application Gateway | ELB covers L4/L7; Azure splits into Load Balancer (L4) and Application Gateway (L7). |
| Direct Connect | Azure ExpressRoute | Dedicated private connectivity from on-premises to cloud. Both support 1Gbps–100Gbps circuits. |
| VPN Gateway | Azure VPN Gateway | Site-to-site and point-to-site VPN over the public internet. |
| AWS PrivateLink | Azure Private Link | Private connectivity to services without traversing the public internet. |
| AWS Transit Gateway | Azure Virtual WAN | Hub-and-spoke network topology for connecting multiple VNets/VPCs. |

---

## Security & Identity

| AWS | Azure | Notes |
|---|---|---|
| IAM | Azure Active Directory + RBAC | Identity and access management. Azure AD is cloud-native; AWS IAM is more granular at the policy level. |
| AWS Organizations | Azure Management Groups | Hierarchical governance across multiple accounts/subscriptions. |
| AWS KMS | Azure Key Vault | Managed encryption key storage. Azure Key Vault also stores secrets and certificates. |
| AWS Shield | Azure DDoS Protection | DDoS mitigation. Both have Standard (free) and Advanced (paid) tiers. |
| AWS WAF | Azure Web Application Firewall | Layer 7 firewall. Azure WAF integrates with Application Gateway and Azure Front Door. |
| CloudTrail | Azure Monitor Activity Log | Audit log of all API calls / management operations. |
| AWS Config | Azure Policy + Security Center | Resource compliance and governance. Azure Defender for Cloud adds threat detection. |
| Secrets Manager | Azure Key Vault (Secrets) | Managed storage and rotation of application secrets. |

---

## Monitoring & Management

| AWS | Azure | Notes |
|---|---|---|
| CloudWatch | Azure Monitor | Metrics, logs, and alerts. Azure Monitor integrates with Log Analytics workspace for querying. |
| CloudTrail | Azure Activity Log | API audit trail across all services. |
| AWS X-Ray | Azure Application Insights | Distributed tracing for microservices. Application Insights also provides APM. |
| AWS Cost Explorer | Azure Cost Management | Cloud spend analysis and budget alerts. |
| CloudFormation | Azure Resource Manager (ARM) / Bicep | Infrastructure as Code. Bicep is ARM's domain-specific language; both support Terraform as an alternative. |
| AWS Systems Manager | Azure Automation + Arc | Patch management, configuration, and hybrid server management. |
| Trusted Advisor | Azure Advisor | Cloud best practice recommendations for cost, performance, security, and reliability. |

---

## Shared Responsibility Model

Both AWS and Azure follow the **shared responsibility model**:

| Layer | AWS/Azure Responsibility | Customer Responsibility |
|---|---|---|
| Physical infrastructure | ✅ Fully managed | — |
| Hypervisor / network fabric | ✅ Fully managed | — |
| Operating system (IaaS) | — | ✅ Customer patches OS |
| Operating system (PaaS) | ✅ Managed | — |
| Application code | — | ✅ Customer owns |
| Data | — | ✅ Customer owns |
| Identity & access | Shared | ✅ Customer configures IAM/AAD |
| Network controls | Shared | ✅ Customer configures VPC/VNet rules |
