# 🚀 Jerney — End-to-End DevSecOps on AWS EKS

![AWS EKS Auto Mode](https://img.shields.io/badge/AWS-EKS%20Auto%20Mode-FF9900?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-Packaging-0F1689?logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Observability-F46800?logo=grafana&logoColor=white)

Jerney is a three-tier application deployed to **Amazon EKS with EKS Auto Mode**. This project demonstrates an end-to-end DevSecOps workflow: infrastructure provisioning with Terraform, container builds, automated security checks, Kubernetes deployment with Helm, GitOps delivery through Argo CD, HTTPS ingress, persistent storage, and monitoring.

![alt text](<screenshots/Application accessed securely via https.png>)

## 📌 Project at a glance

- **Cloud platform:** AWS, in `us-east-1`
- **Infrastructure:** Terraform, Amazon VPC, Amazon EKS Auto Mode
- **Application:** React/Vite frontend, Node.js API, PostgreSQL 16
- **Packaging and orchestration:** Docker, Kubernetes, Helm
- **CI:** GitHub Actions with testing, dependency and security scanning, image publishing, and SBOM generation
- **CD:** Argo CD GitOps; Git is the source of truth for the deployed Helm configuration
- **Ingress and TLS:** AWS Application Load Balancer and AWS Certificate Manager
- **Observability:** Prometheus, Grafana, Alertmanager, kube-state-metrics, and Node Exporter

## 🧱 Application architecture

The application has three tiers. The browser loads the React frontend from Nginx; Nginx forwards `/api` requests to the Node.js backend; and the backend connects to PostgreSQL through an internal Kubernetes Service. The database is not exposed through a public Ingress or LoadBalancer.

```mermaid
flowchart LR
    B["User browser"] -->|"HTTPS"| ALB["AWS Application Load Balancer"]
    ALB --> FS["Frontend Service :80"]
    FS --> N["Nginx frontend Pods :8080"]
    N -->|"React application"| B
    N -->|"/api requests"| BS["Backend Service :5000"]
    BS --> API["Node.js API Pods"]
    API -->|"TCP :5432"| DS["Database Service"]
    DS --> DB["PostgreSQL 16"]
    DB --> PVC["PersistentVolumeClaim"]
    PVC --> EBS[("Encrypted Amazon EBS gp3")]
```

| Tier | Technology | Responsibility |
|---|---|---|
| Frontend | React, Vite, Nginx | Serves the web application and proxies API requests |
| Backend | Node.js | Application logic and database access |
| Database | PostgreSQL 16 | Persistent application data |

## ☁️ AWS Infrastructure Architecture

Terraform provisions the AWS network, EKS cluster, and supporting resources. The environment uses a VPC spanning three Availability Zones, with public and private subnet tiers. The diagram below restores the more detailed infrastructure view from the original README.

```mermaid
flowchart TB
    Internet((Internet))
    DNS["GoDaddy DNS<br/>jerney.ifecloudevopsmaster.online"]
    ACM["AWS Certificate Manager<br/>Public TLS certificate"]
    ALB["AWS Application Load Balancer<br/>Internet-facing · HTTPS 443"]

    subgraph AWS["AWS Account · us-east-1"]
      subgraph VPC["Amazon VPC · 3 Availability Zones"]
        IGW["Internet Gateway"]
        subgraph Public["Public subnets"]
          NAT["NAT Gateway<br/>Single NAT · cost-conscious dev setup"]
          ALB
        end
        subgraph Private["Private subnets"]
          EKS["EKS Control Plane<br/>jerney-eks · Kubernetes 1.36"]
          subgraph AutoMode["EKS Auto Mode data plane"]
            NP1["general-purpose NodePool"]
            NP2["system NodePool"]
            N1["EC2 worker node(s)<br/>Bottlerocket"]
            PODS["Kubernetes workloads<br/>jerney + monitoring namespaces"]
          end
          EBS[("EBS CSI<br/>Encrypted gp3 volumes")]
        end
      end
      ECRNOTE["Docker Hub image registry<br/>Images pulled by Kubernetes"]
      CW["CloudWatch control-plane logs"]
    end

    DNS --> ALB
    ACM -. "TLS certificate" .-> ALB
    Internet --> ALB
    ALB --> PODS
    EKS --> AutoMode
    NP1 --> N1
    NP2 --> N1
    N1 --> PODS
    PODS --> EBS
    PODS -->|"Outbound through NAT as required"| NAT
    NAT --> IGW
    EKS --> CW
    ECRNOTE -. "Image pull" .-> PODS
```

**Infrastructure notes**

- The VPC spans three Availability Zones, with public and private subnet tiers.
- EKS workloads are placed in private subnets; the internet-facing ALB is provisioned in public subnets.
- A single NAT Gateway is used as a development cost-saving trade-off. A production design with stronger Availability Zone resilience would generally consider a NAT Gateway per AZ or an alternative egress design.
- EKS Auto Mode uses NodePools to provision and manage compute capacity. The configured `general-purpose` NodePool allows on-demand instances from compute-, general-purpose-, and memory-optimized families, subject to its instance-generation and architecture requirements.
- The `system` NodePool is enabled as a separate pool for system workloads.
- Encrypted `gp3` EBS volumes provide persistent storage for PostgreSQL and monitoring components.
- The diagram is a logical architecture view, not a literal network topology or a claim that every component is deployed in every Availability Zone.

## 🔁 CI/CD and GitOps

The workflow separates **continuous integration** from **continuous delivery**. GitHub Actions validates the code and publishes versioned images. It then updates the Helm image tags in Git. Argo CD detects that change and reconciles the cluster. The CI workflow does not deploy the application by running `kubectl apply`.

```mermaid
flowchart LR
    DEV["Developer"] --> GIT["GitHub repository"]
    GIT --> GA["GitHub Actions"]

    subgraph CI["Continuous Integration"]
      CHECKS["Tests and linting"]
      SEC["Security and dependency scans"]
      BUILD["Build frontend and backend images"]
      SCAN["Trivy image scan"]
      SBOM["Generate SBOM"]
      PUSH["Push commit-SHA images"]
    end

    GA --> CHECKS
    GA --> SEC
    CHECKS --> BUILD
    SEC --> BUILD
    BUILD --> SCAN
    SCAN --> SBOM
    SBOM --> PUSH
    PUSH --> REG["Docker Hub"]
    PUSH --> UPDATE["Update Helm image tags"]
    UPDATE --> GIT
    GIT --> ARGO["Argo CD"]
    ARGO --> EKS["Amazon EKS"]
    REG -. "Image pull" .-> EKS
```

### Pipeline stages

| Stage | Tools / purpose |
|---|---|
| Validate | Frontend and backend tests, linting, dependency checks |
| Secure | CodeQL, Gitleaks, Trivy filesystem scanning, Checkov, Hadolint |
| Build | Docker Buildx builds frontend and backend images |
| Publish | Images are tagged with the Git commit SHA and pushed to Docker Hub |
| Supply chain | SBOM is generated for the build |
| Update desired state | GitHub Actions updates `helm/jerney/values.yaml` |
| Deploy | Argo CD renders the Helm chart and syncs the desired state to EKS |

**Workflow behavior**

- Triggers: pushes to `main`, pull requests targeting `main`, and manual `workflow_dispatch`.
- Docker Hub credentials are supplied through the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` GitHub Actions secrets.
- The push workflow ignores changes to `helm/jerney/values.yaml` and Markdown files, preventing image-tag updates from causing unnecessary CI runs. Argo CD still sees and deploys the Helm values change.
- Argo CD application: `jerney`, in the `argocd` namespace. Automated sync uses pruning and self-healing.

## ☸️ Kubernetes and application delivery

The application is deployed in the `jerney` namespace. Argo CD runs in `argocd`, while the monitoring stack is isolated in `monitoring`.

| Resource | Purpose |
|---|---|
| Frontend Deployment and Service | Runs Nginx frontend replicas; Service port `80` targets container port `8080` |
| Backend Deployment and Service | Runs Node.js API replicas on port `5000` |
| PostgreSQL Deployment and Service | Internal database access on port `5432` |
| `db-data` PVC | Persistent database storage using encrypted EBS `gp3` |
| `db-secret` | Database connection credentials |
| NetworkPolicies | Express intended frontend-to-backend and backend-to-database traffic restrictions |
| `jerney-ingress` | Routes the public hostname to the frontend Service |

The frontend and backend Deployments use two replicas, rolling updates, health probes, resource requests and limits, and restrictive container security settings where compatible with the images. PostgreSQL uses a persistent volume; its data is not stored only in the container filesystem.

The Kubernetes resources are packaged in the `helm/jerney` chart. Argo CD uses this chart as the deployment source. Cluster-scoped resources such as StorageClasses and IngressClass resources should be managed as shared infrastructure if additional environments are introduced.

## 🌐 Public access and HTTPS

The application was made available at **[https://jerney.ifecloudevopsmaster.online]**.

Traffic follows this path:

`Browser → GoDaddy DNS → AWS ALB → jerney-ingress → frontend Service → Nginx Pods`

The internet-facing ALB terminates TLS using a public ACM certificate in `us-east-1`. The ingress configuration uses the `jerney-alb` IngressClass, IP targets, IPv4, and HTTP-to-HTTPS redirection. The frontend Service forwards traffic to Nginx on container port `8080`.

## 📊 Monitoring and observability

Monitoring is retained as a separate part of the platform. A second Argo CD Application, `monitoring`, deploys `kube-prometheus-stack` into the `monitoring` namespace.

### Monitoring architecture

```mermaid
flowchart TB
    subgraph EKS["Amazon EKS cluster"]
      subgraph APP["jerney namespace"]
        FE["Frontend Pods"]
        BE["Backend Pods"]
        DB["PostgreSQL Pod"]
      end

      subgraph MON["monitoring namespace"]
        KSM["kube-state-metrics"]
        NE["Node Exporter"]
        OP["Prometheus Operator"]
        PROM["Prometheus"]
        AM["Alertmanager"]
        GRAF["Grafana"]
      end

      NODES["EC2 worker nodes"]
    end

    FE --> PROM
    BE --> PROM
    DB --> PROM
    KSM --> PROM
    NODES --> NE
    NE --> PROM
    OP --> PROM
    PROM --> GRAF
    PROM --> AM
```

| Component | Role |
|---|---|
| Prometheus | Scrapes and stores time-series metrics |
| Grafana | Visualizes metrics and dashboards |
| Alertmanager | Handles alert grouping and routing |
| Prometheus Operator | Manages Prometheus-related Kubernetes resources |
| kube-state-metrics | Exposes Kubernetes object and workload-state metrics |
| Node Exporter | Exposes host-level metrics from cluster nodes |
| Metrics Server | Supplies resource metrics for Kubernetes APIs and `kubectl top` |

Prometheus, Grafana, and Alertmanager use persistent EBS volumes. Prometheus retention is configured for seven days with an 8 GB retention-size limit. Grafana is exposed internally as a ClusterIP Service, not through the public application Ingress.

A custom **Jerney Application Monitoring** dashboard displays CPU usage and memory working set by Pod for the `jerney` namespace.

To access Grafana locally:

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Then open `http://localhost:3000`.

## 🔐 Security controls

Security checks and runtime controls are applied across the delivery workflow:

- **Source and dependencies:** CodeQL, Gitleaks, and dependency checks.
- **Infrastructure:** Checkov scans Terraform and supported configuration.
- **Containers:** Hadolint and Trivy filesystem/image scanning.
- **Runtime:** Restricted privilege escalation, dropped Linux capabilities, `RuntimeDefault` seccomp, and read-only root filesystems where supported by the workload.
- **Network:** Kubernetes NetworkPolicies define intended application traffic boundaries. Enforcement depends on the cluster networking policy controller being enabled and healthy.
- **Data and transport:** Encrypted EBS volumes, EKS Secrets encryption, and ACM-managed HTTPS.
- **Credentials:** GitHub Actions secrets and Kubernetes Secrets are used for credentials; secret values should not be committed to Git.

These controls reduce risk but do not prove that the application is vulnerability-free. Secret lifecycle management, image signing, backup/restore testing, and policy enforcement remain useful areas for further hardening.

## 🧰 Deployment and verification

The high-level deployment sequence is:

1. Validate the application locally using the supplementary `deploy/setup.sh` workflow.
2. Provision the VPC, EKS cluster, Auto Mode configuration, and supporting resources with Terraform.
3. Configure cluster access and verify the nodes.
4. Run the GitHub Actions workflow to test, scan, build, and publish the application images.
5. Allow Argo CD to detect the updated Helm values and synchronize the application.
6. Verify the ALB ingress and HTTPS endpoint.
7. Deploy and verify the monitoring Argo CD Application.

Useful commands:

```bash
# Configure access to EKS
aws eks update-kubeconfig --region us-east-1 --name jerney-eks

# Inspect cluster capacity
kubectl get nodes
kubectl get nodepools
kubectl get nodeclaims

# Inspect application resources
kubectl get pods,svc,ingress -n jerney

# Inspect GitOps applications
kubectl get applications -n argocd

# Inspect monitoring
kubectl get pods,pvc -n monitoring
kubectl top nodes
```

Run Terraform commands from the repository's Terraform working directory and review the plan before applying infrastructure changes.

## 🧩 Challenges and lessons learned

A few implementation issues required attention across the application and platform:

- **PostgreSQL security context:** A blanket capability restriction interfered with the official image's initialization. The container needed a limited set of capabilities for directory setup before dropping privileges.

![alt text](<screenshots/investigating application pods crashloopbackoof.png>)

![alt text](<screenshots/error correted and pods running.png>)

- **Metrics API:** `kubectl top` required the EKS managed Metrics Server add-on. Metrics Server serves current resource metrics; Prometheus provides historical time-series monitoring.
- **Cluster capacity:** The monitoring stack introduced additional resource requests, and EKS Auto Mode provisioned further node capacity to schedule workloads.
- **HTTPS ingress:** DNS, ACM certificate validation, IngressClass settings, ALB configuration, Service port, and target port all had to agree.

## 🗂️ Repository layout

```text
Jerney/
├── .github/workflows/       # GitHub Actions CI workflow
├── argocd/                  # Application and monitoring Argo CD apps
├── ingress/                 # Application ingress
├── deploy/                  # Local setup and validation script
├── helm/jerney/             # Application Helm chart
├── terraform/               # AWS infrastructure as code
├── frontend/                # React + Vite application
├── backend/                 # Node.js API
├── screenshots/
└── README.md
```

This is a high-level view of the project areas; check the repository for the exact current filenames and subdirectories.

## 🎥 Demonstrations

### 1. Infrastructure
[Infrastructure Demo](https://github.com/user-attachments/assets/fd7c3151-4103-4e4c-9674-95cd07dc4370)

### 2. Continuous Integration (CI)
[CI Pipeline Demo](https://github.com/user-attachments/assets/98f67031-5a2a-467f-b4d9-6fff5ceecd64)

### 3. Continuous Deployment (CD)
[Argo CD GitOps Demo](https://github.com/user-attachments/assets/b52967d7-8ce2-4312-8120-bace7afd510f)

### 4. Monitoring & Observability
[Monitoring Demo](https://github.com/user-attachments/assets/be5f4895-58cd-4d0b-9150-d4ea626fc8a9)

| Demonstration | What it covers |
|---|---|
| Infrastructure | Terraform, VPC, EKS, and EKS Auto Mode |
| CI | GitHub Actions checks, scans, image build, and publishing |
| CD | Helm, Argo CD synchronization, Kubernetes rollout, and HTTPS access |
| Monitoring | Prometheus, Grafana, and the custom Jerney dashboard |

## 🚀 Outcome

Jerney brings together infrastructure automation, containerization, Kubernetes orchestration, DevSecOps checks, GitOps delivery, persistent storage, secure ingress, and monitoring in one AWS-based implementation.

**Code → GitHub Actions → Security checks and image build → Docker Hub → Helm update → Argo CD → Amazon EKS → AWS ALB and HTTPS → Prometheus and Grafana**

## 📊 Screenshots

![alt text](<screenshots/terraform resources created.png>)

![alt text](<screenshots/EKS created.png>)

![alt text](<screenshots/Updating local kubenetes config.png>)

![alt text](screenshots/ci.png)

![alt text](screenshots/ci2.png)

![alt text](screenshots/ci3.png)

![alt text](<screenshots/argocd installed.png>)

![alt text](<screenshots/argocd application created.png>)

![alt text](<screenshots/ingress application added.png>)

![alt text](<screenshots/configured HTTP & HTTPS Listners.png>)

![alt text](<screenshots/configured HTTP & HTTPS Listners2.png>)

![alt text](<screenshots/listeners and rules.png>)

![alt text](<screenshots/Application accessed securely via https.png>)

![alt text](<screenshots/metrics server successfully updated.png>)

![alt text](<screenshots/monitoring stack deployed1.png>)

![alt text](<screenshots/monitoring stack deployed and running.png>)

![alt text](<screenshots/accessing grafana via port forwarding.png>)

![alt text](<screenshots/Grafana accessed.png>)

![alt text](<screenshots/Grafana dashboard accessed.png>)

![alt text](<screenshots/CPU Dashboard.png>)

![alt text](<screenshots/exploring Jerney namespace in Grafana.png>)





