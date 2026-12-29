# AWS Enterprise Modernization | Architecture Case Study

**Status: Conceptual design only. No AWS resources deployed, migrations performed, or acceptance tests executed.**

This portfolio case study describes a proposed modernization for **Harborline Services**, a fictional company replacing an aging internal order-processing portal and its self-managed PostgreSQL database. The objective is to create a secure, repeatable AWS platform that application teams can operate independently. All requirements, addresses, and targets below are synthetic examples; no client or employer material is used.

## 1. Scope and success criteria

| Requirement | Proposed outcome |
| --- | --- |
| Environment isolation | Separate DEV, TEST, STAGING, and PROD AWS accounts, networks, identities, and data |
| Application delivery | Containerized web/API workloads on Amazon EKS; promote the same immutable image digest through environments |
| Data platform | Amazon RDS for PostgreSQL, private access, encrypted storage and backups, automated point-in-time recovery |
| Hybrid access | Corporate users reach an internal HTTPS endpoint via redundant AWS Direct Connect and an independent Site-to-Site VPN backup |
| Developer access | Dedicated Amazon WorkSpaces Personal environment with managed identities, endpoint controls, and access to nonproduction only |
| Operations | Application-level monitoring, service ownership, alerting, backup/restore procedures, and cost attribution |

**Illustrative targets to validate:** 99.9% monthly PROD application availability, p95 response time below 500 ms for an agreed synthetic read operation, and a regional recovery time objective (RTO) of four hours with a recovery point objective (RPO) of 24 hours. These are design targets, not observed results or AWS service guarantees. A same-Region Multi-AZ deployment does not itself achieve regional DR.

## 2. Logical architecture

The diagram shows the logical control and data paths. Each workload environment has its own independent copy of the private application architecture. The PROD box expands one example; DEV, TEST and STAGING do not share its database or EKS cluster.

```mermaid
flowchart TB
  org["AWS Organizations / Control Tower"]
  org --> sec["Security OU: audit + log archive accounts"]
  org --> netacct["Infrastructure OU: networking + developer access accounts"]
  org --> np["Nonproduction OU: DEV, TEST, STAGING accounts"]
  org --> pr["Production OU: PROD account"]
  corporate["Corporate users & approved admins"] --> dx["Redundant Direct Connect / transit VIFs"]
  corporate --> vpn["Independent Site-to-Site VPN backup"]
  dx --> dxgw["Direct Connect gateway"]
  dxgw --> tgw["Transit Gateway: segmented route tables"]
  vpn --> tgw
  netacct -.-> tgw
  netacct --> ws["WorkSpaces Personal + Managed Microsoft AD"]
  ws --> tgw
  tgw --> dev["DEV VPC"]
  tgw --> test["TEST VPC"]
  tgw --> stage["STAGING VPC"]
  np -.-> dev
  np -.-> test
  np -.-> stage
  tgw --> alb
  pr -.-> alb
  subgraph prod["PROD VPC: two Availability Zones"]
    alb["Internal Application Load Balancer / HTTPS"]
    subgraph az1["AZ A"]
      a["EKS private worker nodes / pods"]
      db["RDS PostgreSQL writer"]
    end
    subgraph az2["AZ B"]
      b["EKS private worker nodes / pods"]
      standby["Synchronous RDS standby"]
    end
    alb --> a
    alb --> b
    a --> db
    b --> db
    db -->|"Multi-AZ replication"| standby
    a --> ep["VPC endpoints / approved egress"]
    b --> ep
  end
  tgw -.-> dns["Route 53 Resolver: conditional DNS forwarding"]
  ep --> services["ECR / S3 / Secrets Manager / other required AWS APIs"]
  a -.-> obs["CloudWatch metrics, logs and traces"]
  b -.-> obs
  db -.-> obs
  tgw -.-> obs
  obs -.-> sec
```

The WorkSpaces-to-PROD path is not permitted by default: separate Transit Gateway route tables, firewall rules, and security groups enforce this boundary. Private DNS and administration paths are explicit dependencies; arrows do not represent unrestricted network access.

## 3. Account factory and governance

| OU / account | Responsibility |
| --- | --- |
| Security / Log archive | Central immutable security evidence with protected retention, restricted write and read paths |
| Security / Audit | Delegated security services and compliance visibility; no routine application deployments |
| Infrastructure / Networking | Transit Gateway, hybrid connectivity, shared DNS and network inspection design |
| Infrastructure / Developer access | WorkSpaces and directory services; bounded access to nonproduction |
| Nonproduction / DEV, TEST, STAGING | Independent workload accounts; engineering, QA and change-control gates respectively |
| Production / PROD | Restricted workload operations with a separately approved release role |

Use AWS Control Tower Account Factory to provision and enroll accounts with approved baselines, rather than creating unmanaged accounts outside the governed structure. Federate workforce access through IAM Identity Center; use short-lived role sessions and protected break-glass access. Apply service control policies (SCPs) to limit maximum permissions, not to grant permissions. Preventive controls address prohibited Regions or security-control tampering, while IAM policies and permission boundaries enforce least privilege. Verify control behavior before promotion; SCPs do not restrict the Organizations management account itself.

Use an organization trail, AWS Config and delegated security monitoring where applicable. Adopt mandatory environment, owner, application, and cost-center tags on supported resources; handle unsupported tag-on-create cases through IaC validation and later compliance checks. Centralized logging access is audit-only; workloads should not be able to alter archived logs.

## 4. Hybrid network and segmentation

### Example non-overlapping CIDR plan

| Network | CIDR |
| --- | --- |
| Corporate (fictional) | 172.22.0.0/16 |
| Shared network services | 10.100.0.0/16 |
| Developer desktops | 10.105.0.0/16 |
| DEV VPC | 10.101.0.0/16 |
| TEST VPC | 10.102.0.0/16 |
| STAGING VPC | 10.103.0.0/16 |
| PROD VPC | 10.104.0.0/16 |

Each environment follows the same illustrative subnet pattern, with X equal to its VPC's second octet:

| Purpose | AZ A | AZ B |
| --- | --- | --- |
| Public egress only, if NAT required | 10.X.0.0/24 | 10.X.1.0/24 |
| Private ingress/load balancer | 10.X.2.0/24 | 10.X.3.0/24 |
| Private EKS nodes/pods | 10.X.16.0/20 | 10.X.32.0/20 |
| Isolated database | 10.X.48.0/24 | 10.X.49.0/24 |
| TGW attachment | 10.X.50.0/28 | 10.X.50.16/28 |

Reserve space for growth and validate actual address demand using EKS VPC CNI pod density, load balancer requirements, available AZs, and future expansion. Public egress subnets are not public-facing application ingress. If external service access is required, use approved, AZ-local NAT gateways or reviewed centralized egress, and compare costs and failure domains.

Use a transit virtual interface over the Direct Connect gateway to the Transit Gateway. Separate PROD and nonproduction TGW route domains and allow only required corporate, shared service, and management prefixes. Configure redundant circuits and devices, BGP route policy, and independent IPsec VPN backup; verify route selection and available backup throughput. Direct Connect is private connectivity, not implicitly encrypted. Require TLS for application/data traffic and evaluate an encryption overlay or suitable MACsec option for the chosen circuit if mandated.

Route 53 Resolver inbound/outbound endpoints and conditional forwarding support private AWS names and corporate domains. Restrict DNS forwarding to the required domains and ensure no loops. Validate the internal ALB hostname and RDS endpoint from authorized sources; network reachability is separate from database authentication and application health.

## 5. Application and data platform

### Amazon EKS

- Private EKS API endpoint. Operators and a controlled CI/CD runner use an approved private management path. Node groups span two AZs; workloads use resource requests/limits, topology spread constraints, deployment probes, disruption budgets, and autoscaling according to measured load.
- An internal Application Load Balancer with a validated TLS certificate terminates HTTPS. AWS Load Balancer Controller maps ingress to service/pod targets; security groups scope app traffic. Use the EKS VPC CNI with planned subnet capacity and Kubernetes network policies. If using security groups for pods, verify support and enforcement mode before restricting the database ingress.
- Build the container once, scan it, then promote the exact image digest from DEV to TEST to STAGING to PROD after approval. Use Amazon ECR repositories and scoped repository permissions. Workloads use EKS Pod Identity with service-specific roles; avoid long-lived credentials in Kubernetes secrets or Git.
- Private image pulls require ECR API and registry endpoints plus an S3 gateway endpoint/route where there is no internet egress. Add required endpoints for chosen identity, monitoring, storage, and controller dependencies (for Pod Identity in an isolated cluster, include EKS Auth). Verify private DNS, endpoint security group TCP 443, endpoint policy, and route association. The EKS management API endpoint and private Kubernetes API are distinct paths.

### Amazon RDS PostgreSQL

- Use smaller Single-AZ instances in DEV/TEST only where downtime is explicitly acceptable; exercise Multi-AZ behavior in STAGING. PROD uses a two-AZ Multi-AZ DB instance rather than a three-AZ Multi-AZ DB cluster because the initial design does not require readable standbys. The synchronous standby is for failover, not read scaling.
- Specify private DB subnet groups across two AZs, no public accessibility, encryption at rest using KMS, and TLS connections. Grant only the intended app/pod security group access to PostgreSQL port 5432. Use Secrets Manager rotation with appropriate network access and retry behavior.
- Define backup retention and verify point-in-time restoration into an isolated instance. An explicitly configured cross-Region backup copy/replication design and tested recovery of dependent resources would be necessary for regional DR; neither is assumed to be deployed.
- Validate the PostgreSQL engine version, extensions, collations, schemas and roles against RDS constraints before migration. Monitor database connections, latency, free storage and query workload. Ensure the application uses the RDS DNS endpoint and reconnects after a failover rather than pinning an IP.

### WorkSpaces Personal

Use dedicated developer subnets and AWS Managed Microsoft AD; register the supported directory and select subnets in two distinct supported AZs. Apply device access policy, authentication safeguards, encryption, controlled egress, patching and appropriately licensed bundles. Test directory/DNS, corporate login, access to development tools, and deliberate denial of direct PROD routes. Compare monthly and hourly running modes against actual utilization; the desktop network is not the application runtime network.

## 6. Modernization plan

| Phase | Deliverables and decision gates |
| --- | --- |
| Discover | Application dependency inventory, traffic and data baselines, criticality, license/engine compatibility, RTO/RPO and business-owner signoff |
| Establish foundation | Account enrollment, regional baseline, hybrid routing/DNS, IAM, logging, budgets, non-overlap review and connectivity checks |
| Pilot DEV | Containerize one service, build ECR pipeline, create private cluster and RDS test data; run function and security acceptance cases |
| TEST/STAGING | Migrate synthetic or explicitly approved data, rehearse rollback, validate traffic/load, access controls, Multi-AZ failover and restore |
| PROD cutover | Change window, approved recovery point, write freeze, verified full load and change data capture (CDC) catch-up, data reconciliation, traffic switch, signoff |
| Operate | Production supervision, alarms, patch/upgrade ownership, spend optimization, DR exercises and retirement only after approved stabilization |

For a compatible self-managed PostgreSQL source, AWS Database Migration Service (DMS) full load + CDC is a candidate for moving data while source traffic continues. Prepare the target schema, review logical replication prerequisites and retained WAL capacity, monitor full load failures, source/target CDC lag, and data validation. DMS does not automatically migrate every database object or guarantee zero data loss. Rehearse exact cutover and rollback for the application and business owners. See [cutover and acceptance plan](CUTOVER.md).

## 7. Observability, reliability and FinOps

- CloudWatch Container Insights provides cluster, node and pod telemetry; instrument application request rate, failures, latency and traces with suitable OpenTelemetry / Application Signals configuration. A healthy node or Ready pod alone cannot prove the portal works.
- Monitor internal ALB target health and response codes, EKS control-plane logs, pod restarts and pending deployments, database capacity/connections, DMS replication lag, DX/VPN tunnel state and private DNS checks. Route actionable alarms to the appropriate owner and verify alert delivery and recovery notifications.
- A private synthetic check from a representative source should verify TLS/HTTP status, expected response content and an approved database-backed read. Record p95 latency and availability against explicitly agreed indicators.
- Use Cost Explorer and account budgets for actual/forecast thresholds such as 80%, 100%, and forecast 100% of the agreed monthly amount. Budgets are notifications, not guaranteed immediate spend caps. Activate resource cost allocation tags in Billing.
- Primary cost drivers include EKS clusters and worker capacity, Multi-AZ RDS, NAT/Transit Gateway/Direct Connect data processing, interface endpoints, WorkSpaces and directory services, CloudWatch ingestion/retention, and backups. Right-size from measured usage; schedule nonproduction desktops and compute only where operationally safe; retain enough capacity to meet agreed recovery and availability goals. Do not purchase commitments before stable utilization is known.

## 8. Portfolio acceptance status

| Validation | Evidence to collect | Status |
| --- | --- | --- |
| Account isolation | Control evaluation, role permission/deny results, log delivery | Planned |
| Hybrid failover | BGP route/traffic before and after authorized DX interruption; DNS and transaction recovery | Planned |
| EKS deployment | Signed-off image digest, rollout state, approved synthetic response, rollback evidence | Planned |
| Data migration | DMS task status, validated rows/checksums and lag, application reconciling checks | Planned |
| Data recovery | Restored backup ID/time, measured RPO/RTO, functional smoke test | Planned |
| Cost | Regional AWS Pricing Calculator assumptions and measured usage after pilot | Planned |

No infrastructure deployment, test result, migration count, savings figure, or service-level outcome is claimed.

## References

- [AWS Control Tower multi-account strategy](https://docs.aws.amazon.com/controltower/latest/userguide/aws-multi-account-landing-zone.html)
- [AWS EKS VPC and subnet considerations](https://docs.aws.amazon.com/eks/latest/best-practices/subnets.html)
- [AWS EKS private clusters](https://docs.aws.amazon.com/eks/latest/userguide/private-clusters.html)
- [AWS Direct Connect Gateway / Transit Gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)
- [AWS Direct Connect Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)
- [RDS Multi-AZ DB instance deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
- [RDS automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html)
- [WorkSpaces Personal VPC requirements](https://docs.aws.amazon.com/workspaces/latest/adminguide/amazon-workspaces-vpc.html)
- [AWS DMS PostgreSQL source requirements](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Source.PostgreSQL.html)
- [AWS DMS data validation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html)
- [CloudWatch Container Insights for EKS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html)
- [AWS Budgets best practices](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html)
