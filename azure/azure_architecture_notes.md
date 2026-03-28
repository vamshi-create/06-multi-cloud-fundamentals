# Azure Architecture & Core Services Notes
## AZ-900 · AI-900 · DP-900 Multi-Cloud Fundamentals Portfolio

---

## 1. Azure Global Infrastructure

### Regions and Availability Zones
- **Region**: A geographic area containing one or more data centers (e.g. East US, West Europe).
- **Availability Zone (AZ)**: Physically separate data centers within a region. Minimum 3 per AZ-enabled region.
- **Region Pair**: Each Azure region is paired with another region ≥300 miles away for disaster recovery.
- **Sovereign Regions**: Azure Government (US), Azure China 21Vianet — physically isolated from the global network.

### Resource Hierarchy
```
Azure Account
└── Management Groups (optional governance layer)
    └── Subscriptions (billing boundary)
        └── Resource Groups (logical grouping)
            └── Resources (VMs, SQL DBs, Storage accounts...)
```

---

## 2. Cloud Service Models

| Model | You Manage | Azure Manages | Examples |
|---|---|---|---|
| IaaS | OS, runtime, app, data | Hardware, network, virtualization | Azure VMs, Azure Disk Storage |
| PaaS | App code, data | OS, runtime, middleware, infrastructure | Azure App Service, Azure SQL, Azure ML |
| SaaS | Nothing (just use it) | Everything | Microsoft 365, Dynamics 365, Power BI |
| Serverless | Business logic only | Scaling, OS, runtime, infrastructure | Azure Functions, Logic Apps |

---

## 3. Core Azure Services

### Compute
| Service | Use Case | Notes |
|---|---|---|
| Azure Virtual Machines | IaaS VMs (Windows/Linux) | Full OS control. Supports Spot Instances for cost savings. |
| Azure App Service | Web apps, REST APIs | PaaS, auto-scale, built-in CI/CD from GitHub. |
| Azure Functions | Event-driven serverless | Triggered by HTTP, timer, queue, Event Hub. |
| Azure Kubernetes Service | Managed Kubernetes | Integrates with Azure AD, Azure Monitor, Azure Container Registry. |
| Azure Container Instances | Single container | Fast startup, no orchestration overhead. |
| Azure Batch | HPC / parallel compute | Manages pools of VMs for batch workloads. |

### Storage
| Service | Use Case | Storage Type |
|---|---|---|
| Azure Blob Storage | Unstructured objects (images, backups, logs) | Hot / Cool / Archive tiers |
| Azure Files | SMB / NFS file shares | Mount as network drive from VM or on-prem |
| Azure Disk Storage | VM OS and data disks | Premium SSD / Standard SSD / HDD |
| Azure Data Lake Gen2 | Big data analytics | Hierarchical namespace, fine-grained ACLs |
| Azure Queue Storage | Async messaging | Up to 64KB per message, 7 days TTL |
| Azure Table Storage | NoSQL key-value | Cheap, simple; superseded by Cosmos DB for most use cases |

### Networking
| Service | Purpose |
|---|---|
| Azure Virtual Network (VNet) | Isolated private network, subnets, peering |
| Network Security Groups (NSG) | Stateful L4 firewall rules on subnets/NICs |
| Azure Load Balancer | L4 TCP/UDP load balancing within a region |
| Azure Application Gateway | L7 HTTP load balancer with WAF |
| Azure Front Door | Global L7 load balancer + CDN + WAF |
| Azure VPN Gateway | Site-to-site / point-to-site VPN |
| Azure ExpressRoute | Private dedicated connection from on-prem |
| Azure DNS | Domain name resolution, private zones |

---

## 4. Identity & Security

### Azure Active Directory (Azure AD)
- Cloud-native identity and access management (IAM) service.
- Supports Multi-Factor Authentication (MFA), Conditional Access, Privileged Identity Management (PIM).
- **Tenant**: A dedicated instance of Azure AD for an organization.
- **Service Principal**: An application identity for automated access (CI/CD pipelines, scripts).
- **Managed Identity**: An automatically managed service identity for Azure resources — eliminates credential management.

### RBAC (Role-Based Access Control)
```
Scope: Management Group > Subscription > Resource Group > Resource
Roles: Owner | Contributor | Reader | Custom roles
```

Common built-in roles:
| Role | Permissions |
|---|---|
| Owner | Full access + manage access |
| Contributor | Full access, cannot manage access |
| Reader | View-only |
| User Access Administrator | Manage access only |

### Azure Key Vault
- Stores **secrets** (connection strings, passwords), **keys** (encryption keys), and **certificates**.
- Supports Hardware Security Modules (HSM-backed keys).
- Access via RBAC or Key Vault access policies.
- Enable **soft-delete** and **purge protection** for production vaults.

---

## 5. Cost Management

### Pricing Factors
- **Compute**: VM size × uptime hours. Spot/Reserved instances for savings.
- **Storage**: GB stored + read/write transactions + egress data transfer.
- **Networking**: Inbound is free. Outbound charges apply. Cross-region transfer charges apply.
- **Licensing**: Windows VMs include Windows Server license. Use Azure Hybrid Benefit to bring existing SQL Server / Windows licenses.

### Cost Optimization Strategies
| Strategy | Savings |
|---|---|
| Reserved Instances (1yr / 3yr) | Up to 72% vs pay-as-you-go |
| Azure Spot VMs | Up to 90% vs pay-as-you-go |
| Azure Hybrid Benefit | Up to 40% savings on Windows/SQL |
| Auto-shutdown dev/test VMs | Eliminate overnight idle costs |
| Right-sizing | Downsize over-provisioned VMs |
| Azure Advisor recommendations | Automated cost recommendations |

### TCO Calculator vs Azure Pricing Calculator
- **TCO Calculator**: Estimates savings vs on-premises infrastructure.
- **Pricing Calculator**: Estimates monthly Azure costs for a planned architecture.

---

## 6. Governance & Compliance

### Azure Policy
- Define rules that Azure resources must comply with.
- **Policy effects**: Deny (block creation), Audit (log non-compliance), Append (add fields), Modify (change properties).
- **Initiatives**: Groups of related policies (e.g. ISO 27001, PCI-DSS built-in initiatives).

### Azure Blueprints
- Package together: Role assignments + Policy assignments + ARM templates + Resource groups.
- Enforces consistent environments across subscriptions (e.g. landing zone blueprints).

### Microsoft Defender for Cloud
- Unified security posture management and threat protection.
- **Secure Score**: Quantifies your security posture (0–100%).
- **Recommendations**: Prioritized list of security improvements.
- **Alerts**: Threat detection across VMs, SQL, containers, networks.

---

## 7. Azure AI Services (AI-900)

| Service | Capability |
|---|---|
| Azure Computer Vision | Analyze images: tags, captions, objects, OCR |
| Azure Face API | Face detection, verification, identification |
| Azure Speech Service | Speech-to-text, text-to-speech, translation |
| Azure Language Service | NER, sentiment, key phrases, summarization |
| Azure Translator | Real-time text translation (100+ languages) |
| Azure OpenAI Service | GPT-4, DALL-E, embeddings via managed API |
| Azure Bot Service | Build conversational AI on multiple channels |
| Azure Document Intelligence | Form and document data extraction |
| Azure Content Safety | Detect harmful text, images, and video content |

### Responsible AI Principles
1. **Fairness** — AI systems should treat all people fairly.
2. **Reliability & Safety** — AI systems should perform reliably and safely.
3. **Privacy & Security** — AI systems should be secure and respect privacy.
4. **Inclusiveness** — AI systems should empower everyone.
5. **Transparency** — AI systems should be understandable.
6. **Accountability** — People should be accountable for AI systems.

---

## 8. Azure Data Services (DP-900)

### Relational vs Non-Relational
| Aspect | Relational (SQL) | Non-Relational (NoSQL) |
|---|---|---|
| Schema | Fixed, predefined | Flexible, dynamic |
| Scale | Vertical (scale up) | Horizontal (scale out) |
| Transactions | ACID guaranteed | BASE (eventual consistency) |
| Query language | SQL | Varies (API, document query, etc.) |
| Best for | Structured business data | Semi-structured, high-velocity, global |

### Azure Data Services Map
| Workload | Azure Service |
|---|---|
| OLTP (transactions) | Azure SQL Database, Azure DB for PostgreSQL/MySQL |
| OLAP (analytics) | Azure Synapse Analytics |
| NoSQL documents | Azure Cosmos DB (Core API) |
| Time-series / IoT | Azure Cosmos DB, Azure Data Explorer |
| Big data processing | Azure HDInsight (Spark), Azure Databricks |
| Data orchestration | Azure Data Factory |
| Data lake | Azure Data Lake Storage Gen2 |
| Real-time streaming | Azure Event Hub, Azure Stream Analytics |
