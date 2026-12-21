# 🚀 Jerney --- End-to-End DevSecOps Implementation on AWS EKS

```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/AWS-EKS%20Auto%20Mode-FF9900?logo=amazonaws&logoColor=white" alt="AWS EKS Auto Mode" />`{=html}
`<img src="https://img.shields.io/badge/Terraform-Infrastructure%20as%20Code-7B42BC?logo=terraform&logoColor=white" alt="Terraform" />`{=html}
`<img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes" />`{=html}
`<img src="https://img.shields.io/badge/Helm-Packaging-0F1689?logo=helm&logoColor=white" alt="Helm" />`{=html}
`<img src="https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white" alt="Argo CD" />`{=html}
`<img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions" />`{=html}
`<img src="https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white" alt="Prometheus" />`{=html}
`<img src="https://img.shields.io/badge/Grafana-Observability-F46800?logo=grafana&logoColor=white" alt="Grafana" />`{=html}
```{=html}
</p>
```
## 📌 Project Overview

Jerney is an end-to-end DevSecOps implementation that takes a
containerized, three-tier application from local validation to a
production-style deployment on **Amazon Elastic Kubernetes Service
(Amazon EKS) with EKS Auto Mode**.

The project brings together infrastructure as code, containerization,
Kubernetes, Helm, automated security checks, continuous integration,
container image publishing, GitOps-based continuous delivery, HTTPS
ingress, persistent storage, and monitoring.

The main objective was to build a repeatable delivery workflow in which:

-   ☁️ AWS infrastructure is provisioned and managed with Terraform.
-   📦 The frontend, backend and database run as separate application
    components.
-   🔐 Security and quality checks run as part of the CI workflow.
-   🐳 Versioned frontend and backend images are published to Docker
    Hub.
-   🔄 GitHub Actions updates the Helm deployment configuration with the
    commit SHA.
-   🚀 Argo CD detects the Git change and reconciles the cluster to the
    desired state.
-   📊 Prometheus collects infrastructure and Kubernetes metrics, while
    Grafana provides dashboards.

> **Project scope:** This README focuses on the cloud infrastructure,
> CI/CD, Kubernetes deployment, GitOps, security controls, HTTPS, and
> monitoring work. A `deploy/` folder also contains a `setup.sh` script
> used for local application setup and validation. That local workflow
> is supplementary; the primary project implementation is the AWS/EKS
> delivery platform described below.

## 🎯 Key Outcomes

-   Infrastructure provisioned through reusable Terraform modules.
-   Amazon EKS cluster using **EKS Auto Mode** and managed compute
    capacity.
-   Private application workloads deployed in the `jerney` namespace.
-   Frontend and backend deployed with multiple replicas and Kubernetes
    health checks.
-   PostgreSQL backed by persistent Amazon EBS storage.
-   Kubernetes NetworkPolicies designed to restrict application traffic.
-   Helm chart used to package application Kubernetes resources.
-   GitHub Actions pipeline for tests, security scanning, image builds,
    SBOM generation and image publishing.
-   Argo CD used for GitOps continuous delivery; the pipeline does not
    directly deploy with `kubectl`.
-   AWS ALB-based ingress with ACM-managed TLS certificate and HTTPS
    redirection.
-   Prometheus and Grafana deployed through a separate Argo CD
    Application.
-   Custom Grafana dashboard showing Jerney CPU and memory usage by Pod.

## 🧱 Application Architecture

The application is composed of three main tiers:

  -----------------------------------------------------------------------
  Tier                    Technology              Responsibility
  ----------------------- ----------------------- -----------------------
  Web / presentation      React, Vite, Nginx      Serves the built
                                                  frontend and forwards
                                                  `/api` requests to the
                                                  backend

  Application / API       Node.js                 Handles application
                                                  logic and database
                                                  interactions

  Data                    PostgreSQL 16           Persists application
                                                  data
  -----------------------------------------------------------------------

The frontend is served by Nginx on **container port 8080**. The
Kubernetes frontend Service exposes port 80 and forwards traffic to
target port 8080. The backend listens on port 5000, and PostgreSQL
listens on port 5432.

### Application request flow

``` mermaid
flowchart TD
    U[🌐 User's browser] -->|HTTPS| ALB[AWS Application Load Balancer]
    ALB -->|Ingress route /| FSVC[Frontend ClusterIP Service :80]
    FSVC -->|targetPort 8080| NGINX[Nginx frontend Pods]
    NGINX -->|Static React application| U
    NGINX -->|/api reverse proxy| BSVC[Backend ClusterIP Service :5000]
    BSVC --> API[Node.js backend Pods]
    API -->|PostgreSQL protocol :5432| DSVC[Database ClusterIP Service]
    DSVC --> DB[PostgreSQL 16 Pod]
    DB --> PVC[PersistentVolumeClaim: db-data]
    PVC --> EBS[(Amazon EBS gp3 volume)]
```

The browser reaches the application through the public ALB over HTTPS.
The ALB routes requests to the frontend Service. Nginx serves the static
frontend and proxies API requests to the backend Service. The backend
connects to PostgreSQL through the internal database Service.

The database is not exposed through a public LoadBalancer or Ingress. It
is reached internally by the backend.

## 🏗️ AWS Infrastructure Architecture

The infrastructure is provisioned with Terraform and uses Amazon EKS
Auto Mode for Kubernetes compute and selected infrastructure
integrations.

### Infrastructure diagram

``` mermaid
flowchart TB
    Internet((🌍 Internet))
    DNS[GoDaddy DNS<br/>jerney.ifecloudevopsmaster.online]
    ACM[AWS Certificate Manager<br/>Public TLS certificate]
    ALB[AWS Application Load Balancer<br/>Internet-facing · HTTPS 443]

    subgraph AWS["☁️ AWS Account · us-east-1"]
      subgraph VPC["Amazon VPC · 3 Availability Zones"]
        IGW[Internet Gateway]
        subgraph Public["Public subnets"]
          NAT[NAT Gateway<br/>Single NAT · cost-conscious dev setup]
          ALB
        end
        subgraph Private["Private subnets"]
          EKS[EKS Control Plane<br/>jerney-eks · Kubernetes 1.36]
          subgraph AutoMode["EKS Auto Mode data plane"]
            NP1[general-purpose NodePool]
            NP2[system NodePool]
            N1[EC2 worker node(s)<br/>Bottlerocket]
            PODS[Kubernetes workloads<br/>jerney + monitoring namespaces]
          end
          EBS[(EBS CSI<br/>Encrypted gp3 volumes)]
        end
      end
      ECRNOTE[Docker Hub image registry<br/>Images pulled by Kubernetes]
      CW[CloudWatch control-plane logs]
      ACM
    end

    DNS --> ALB
    ACM -. TLS certificate .-> ALB
    Internet --> ALB
    ALB --> PODS
    EKS --> AutoMode
    NP1 --> N1
    NP2 --> N1
    N1 --> PODS
    PODS --> EBS
    PODS -->|Outbound through NAT as required| NAT
    NAT --> IGW
    EKS --> CW
    ECRNOTE -. Image pull .-> PODS
```

**Diagram notes**

-   The VPC spans three Availability Zones, with public and private
    subnet tiers.
-   EKS workloads are placed in private subnets; the internet-facing ALB
    is provisioned in public subnets.
-   A single NAT Gateway was selected as a development/cost-saving
    trade-off. A production design with stronger Availability Zone
    resilience would generally consider a NAT Gateway per AZ or an
    alternative egress design.
-   EKS Auto Mode uses NodePools to provision and manage compute
    capacity. The configured `general-purpose` NodePool allows on-demand
    instances from compute-, general-purpose- and memory-optimized
    families, subject to its instance-generation and architecture
    requirements.
-   The `system` NodePool is also enabled. The supplied configuration
    confirms it exists, but does not show a node currently assigned to
    it.
-   EBS volumes provide persistent storage for PostgreSQL and monitoring
    components.
-   The diagram is a logical architecture view, not a literal network
    topology or a claim that every component is deployed in every
    Availability Zone.

## ☁️ Infrastructure as Code --- Terraform

Terraform is used to provision and manage the AWS infrastructure. The
implementation uses the community-maintained Terraform modules:

-   `terraform-aws-modules/vpc/aws` (5.x series)
-   `terraform-aws-modules/eks/aws` (20.x series)

### Infrastructure resources and configuration

  -------------------------------------------------------------------------
  Resource                            Implementation / purpose
  ----------------------------------- -------------------------------------
  Amazon VPC                          Isolated network for the EKS
                                      environment

  Availability Zones                  Three AZs selected from available
                                      zones

  Public subnets                      ALB placement and internet-facing
                                      ingress

  Private subnets                     EKS workloads and worker nodes

  Internet Gateway                    Internet connectivity for public
                                      subnets

  NAT Gateway                         Outbound connectivity from private
                                      subnets; one NAT used for development
                                      cost control

  Route tables                        Route traffic between subnet tiers
                                      and gateways

  Amazon EKS cluster                  `jerney-eks`

  EKS control-plane logging           Enabled for supported control-plane
                                      log types

  EKS secrets encryption              Enabled for Kubernetes Secrets at
                                      rest

  EKS authentication                  EKS API authentication mode

  EKS Auto Mode                       Enabled with `general-purpose` and
                                      `system` NodePools

  EKS NodeClass                       Default NodeClass referenced by the
                                      NodePools

  Metrics Server add-on               EKS managed add-on for resource
                                      metrics and `kubectl top`

  EBS CSI integration                 EKS Auto Mode EBS provisioner for
                                      persistent block storage

  ACM certificate                     Public certificate for
                                      `jerney.ifecloudevopsmaster.online`

  Application Load Balancer           Internet-facing ALB provisioned by
                                      EKS Auto Mode ingress integration

  CloudWatch                          EKS control-plane log destination
  -------------------------------------------------------------------------

### EKS Auto Mode

EKS Auto Mode manages compute capacity using Kubernetes scheduling
information and the configured NodePools. When Pods cannot be scheduled
because the existing nodes do not have sufficient compatible capacity,
Auto Mode can provision additional EC2 capacity that satisfies the
NodePool requirements.

The project uses two NodePools:

-   **`general-purpose`** --- on-demand capacity; supports `c`, `m` and
    `r` instance categories, instance generation greater than 4, AMD64
    and Linux.
-   **`system`** --- a separate NodePool intended for system workloads.

The `general-purpose` NodePool is configured with consolidation for
empty or underutilized nodes and a node expiration period of 336 hours.
NodePool requirements and disruption settings should be reviewed
alongside workload requests and cost controls.

> Auto Mode provisions compute capacity; it does not automatically
> create every Kubernetes resource. Storage, ingress, networking
> policies and add-ons still require the relevant Kubernetes resources
> and configuration.

## 📦 Containerization

Docker is used to package the frontend and backend into independently
deployable images.

### Images

  Component   Image repository              Container port
  ----------- --------------------------- ----------------
  Frontend    `ifeday0/jerney-frontend`               8080
  Backend     `ifeday0/jerney-backend`                5000
  Database    `postgres:16-alpine`                    5432

The frontend image contains the Vite production build served by Nginx.
Nginx listens on port 8080 in the container. The backend image contains
the Node.js API and its runtime dependencies.

The PostgreSQL image is pulled from its upstream image registry; the
project uses a persistent volume rather than relying on the container
filesystem for database data.

### Image versioning

Frontend and backend images are tagged with the Git commit SHA:

``` text
ifeday0/jerney-frontend:<commit-sha>
ifeday0/jerney-backend:<commit-sha>
```

Using an immutable commit-based tag makes it possible to identify the
source revision associated with a deployed image and avoids relying on a
mutable `latest` tag.

## ☸️ Kubernetes Deployment

The application runs in the `jerney` namespace. The monitoring stack
runs separately in `monitoring`, and Argo CD runs in `argocd`.

### Application resources

  -----------------------------------------------------------------------
  Resource                Name                    Purpose
  ----------------------- ----------------------- -----------------------
  Namespace               `jerney`                Isolates application
                                                  resources

  Deployment              `jerney-frontend`       Manages frontend
                                                  replicas

  Service                 `jerney-frontend`       Internal frontend
                                                  access on port 80

  Deployment              `jerney-backend`        Manages Node.js API
                                                  replicas

  Service                 `jerney-backend`        Internal API access on
                                                  port 5000

  Deployment              `jerney-db`             Runs PostgreSQL

  Service                 `jerney-db`             Internal database
                                                  access on port 5432

  PersistentVolumeClaim   `db-data`               Requests persistent
                                                  database storage

  Secret                  `db-secret`             Supplies database
                                                  credentials

  StorageClass            `jerney-ebs-sc`         Provisions encrypted
                                                  gp3 EBS volumes

  NetworkPolicy           Database ingress policy Allows database traffic
                                                  from backend Pods

  NetworkPolicy           Backend ingress policy  Allows API traffic from
                                                  frontend Pods

  IngressClassParams      `jerney-alb-params`     Configures EKS Auto
                                                  Mode ALB behavior

  IngressClass            `jerney-alb`            Selects the EKS ALB
                                                  controller

  Ingress                 `jerney-ingress`        Routes the application
                                                  hostname to the
                                                  frontend Service
  -----------------------------------------------------------------------

### Workload design

-   Frontend and backend use two replicas each.
-   Deployments use rolling updates with `maxSurge: 1` and
    `maxUnavailable: 0`.
-   Liveness/readiness probes are configured for the application
    containers.
-   Resource requests and limits are defined to guide scheduling and
    constrain resource consumption.
-   Application containers use restrictive security settings, including
    disabled privilege escalation, dropped Linux capabilities and
    read-only root filesystems where configured.
-   Pod-level seccomp uses `RuntimeDefault`.
-   Application Pods disable automatic ServiceAccount token mounting
    where Kubernetes API access is not required.
-   The backend uses a temporary memory-backed `/tmp` volume because its
    root filesystem is read-only.

### Database persistence and initialization

The PostgreSQL workload uses the `db-data` PVC and the `jerney-ebs-sc`
StorageClass. The StorageClass provisions encrypted `gp3` EBS volumes
using the EKS Auto Mode EBS CSI provisioner.

The database environment is supplied through the `db-secret` Secret:

-   `POSTGRES_USER`
-   `POSTGRES_PASSWORD`
-   `POSTGRES_DB`

The backend receives the corresponding connection settings:

-   `DB_USER`
-   `DB_PASSWORD`
-   `DB_HOST=jerney-db`
-   `DB_PORT=5432`
-   `DB_NAME`

Kubernetes Secret values should not be committed to Git as plaintext or
base64-encoded data. Base64 is an encoding, not encryption. A stronger
future enhancement is to retrieve secrets from AWS Secrets Manager using
an external secrets integration.

### StorageClass

The application StorageClass is configured with:

-   EBS volume type: `gp3`
-   Encryption: enabled
-   Reclaim policy: `Retain`
-   Volume binding: `WaitForFirstConsumer`
-   Volume expansion: enabled

The `Retain` reclaim policy helps prevent automatic deletion of the
underlying volume when a PVC is released. It also means administrators
must manage retained volumes and clean them up deliberately when no
longer needed.

### NetworkPolicies

Two namespace-level policies express the intended application traffic
flow:

1.  **Database policy:** only backend Pods are permitted to connect to
    PostgreSQL on TCP port 5432.
2.  **Backend policy:** only frontend Pods are permitted to connect to
    the backend on TCP port 5000.

NetworkPolicies only take effect when the cluster networking
implementation enforces them. The EKS VPC CNI network policy controller
must be enabled and healthy; creating the policy objects alone is not
proof that traffic is being restricted. Validate enforcement with
connectivity tests.

## ⛵ Helm Packaging

The Jerney Kubernetes application resources are packaged in a Helm chart
under:

``` text
helm/
└── jerney/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── ...
        ├── ingress-class-params.yaml
        ├── ingress-class.yaml
        └── ingress.yaml
```

The chart provides reusable templates and centralizes configurable
values such as image repositories, image tags and replica counts.

The chart is the deployment package consumed by Argo CD. The workflow
updates the image tags in `helm/jerney/values.yaml` to the commit SHA
produced by the CI run.

Cluster-scoped resources such as `StorageClass`, `IngressClass` and
`IngressClassParams` require special consideration if the project later
expands to multiple environments. They should be managed once as shared
cluster infrastructure rather than duplicated independently by every
environment release.

## 🔁 CI/CD and GitOps Workflow

The project separates **continuous integration** from **continuous
delivery**:

-   GitHub Actions validates source code, performs security checks,
    builds and scans images, publishes them, generates an SBOM, and
    updates the Helm image tags.
-   Argo CD watches the Git repository and deploys the desired state
    from the Helm chart.
-   GitHub Actions does not directly run `kubectl apply` against the
    cluster to deploy the application.

### CI/CD architecture diagram

``` mermaid
flowchart TD
    DEV[👩‍💻 Developer] -->|Commit / Pull Request| GIT[GitHub repository]
    GIT --> GA[GitHub Actions workflow]

    subgraph CI["🔎 Continuous Integration"]
      TEST[Frontend and backend checks]
      SCA[Dependency / SCA checks]
      CODE[CodeQL analysis]
      SECRET[Gitleaks secret scanning]
      TRIVY[Trivy filesystem and image scanning]
      CHECKOV[Checkov IaC and configuration scanning]
      HADOLINT[Dockerfile linting]
      BUILD[Build frontend and backend images]
      SBOM[Generate SBOM]
    end

    GA --> TEST
    GA --> SCA
    GA --> CODE
    GA --> SECRET
    GA --> TRIVY
    GA --> CHECKOV
    GA --> HADOLINT
    TEST --> BUILD
    SCA --> BUILD
    CODE --> BUILD
    SECRET --> BUILD
    TRIVY --> BUILD
    CHECKOV --> BUILD
    HADOLINT --> BUILD
    BUILD --> SBOM
    BUILD -->|Push commit-SHA tags| DH[Docker Hub]

    BUILD -->|Update image tags| HELM[helm/jerney/values.yaml]
    HELM -->|Commit and push change| GIT
    GIT -->|Detect desired-state change| ARGO[Argo CD]
    ARGO -->|Render Helm chart and reconcile| EKS[Amazon EKS]
    DH -. Image pull .-> EKS
```

### Workflow triggers

The GitHub Actions workflow is configured to run on:

-   Pushes to `main`.
-   Pull requests targeting `main`.
-   Manual execution through `workflow_dispatch`.

The push trigger ignores changes to:

``` yaml
paths-ignore:
  - 'helm/jerney/values.yaml'
  - '**.md'
```

This prevents the workflow from repeatedly triggering when the workflow
itself updates the Helm values file with new image tags, and avoids
running CI for documentation-only changes. A push that changes both an
ignored file and a non-ignored file can still trigger the workflow.

### CI stages and security tooling

  -----------------------------------------------------------------------
  Stage / tool                        Purpose
  ----------------------------------- -----------------------------------
  Frontend/backend test and lint jobs Validate application changes

  npm dependency checks / audit       Identify known dependency
                                      vulnerabilities

  CodeQL                              Static analysis for supported
                                      JavaScript/TypeScript code

  Gitleaks                            Detect accidentally committed
                                      secrets

  Trivy filesystem scan               Scan source, dependencies and
                                      configuration for findings

  Trivy image scan                    Scan built container images

  Checkov                             Scan Terraform and supported
                                      configuration for security
                                      misconfigurations

  Hadolint                            Lint Dockerfiles

  Docker Buildx                       Build container images

  SBOM generation                     Produce a software bill of
                                      materials

  Docker Hub push                     Publish versioned frontend and
                                      backend images
  -----------------------------------------------------------------------

The workflow uses GitHub Actions permissions and repository secrets for
publishing. Docker Hub credentials are stored as GitHub Actions secrets,
not hard-coded in the workflow.

Expected repository secrets:

-   `DOCKERHUB_USERNAME`
-   `DOCKERHUB_TOKEN`

The Docker Hub token needs the permissions required to push the project
images.

### Why the workflow ignores Helm values changes

After a successful image build, the workflow updates
`helm/jerney/values.yaml` with the new commit SHA. If that update
triggered another full CI run, it could create an unnecessary loop.

The `paths-ignore` rule prevents this. Argo CD still monitors the
repository and sees the Helm values change, so the new image version is
deployed even though GitHub Actions does not run again for that
values-only commit.

### Continuous delivery with Argo CD

The application Argo CD Application is named `jerney` and is stored in
the `argocd` namespace. It points to:

``` text
Repository: https://github.com/Ifeday0/Jerney.git
Branch:     main
Chart path: helm/jerney
Namespace:  jerney
```

The Application uses automated sync with:

-   `prune: true` --- removes resources that are no longer defined in
    the desired chart state.
-   `selfHeal: true` --- reconciles supported live-cluster drift back to
    the Git-defined state.
-   `CreateNamespace=true` --- allows Argo CD to create the target
    namespace if needed.

This is GitOps: Git is the source of truth for the declared deployment
state, and Argo CD continuously compares the live cluster with that
desired state.

## 🌐 Ingress, DNS and HTTPS

The application is exposed through an internet-facing AWS Application
Load Balancer provisioned through **EKS Auto Mode ingress integration**.

### Ingress path

``` text
Browser
  |
  | https://jerney.ifecloudevopsmaster.online
  v
GoDaddy DNS (CNAME)
  |
  v
AWS Application Load Balancer
  |
  | TLS certificate from ACM
  | HTTP-to-HTTPS redirect
  v
Ingress: jerney-ingress
  |
  v
Service: jerney-frontend :80
  |
  v
Nginx frontend Pods :8080
```

### Configuration

-   Hostname: `jerney.ifecloudevopsmaster.online`
-   DNS provider: GoDaddy
-   Ingress class: `jerney-alb`
-   IngressClassParams: `jerney-alb-params`
-   Load balancer scheme: internet-facing
-   Target type: IP
-   Address family: IPv4
-   TLS certificate: AWS Certificate Manager public certificate in
    `us-east-1`
-   Listener ports: HTTP 80 and HTTPS 443
-   HTTP traffic redirects to HTTPS
-   Ingress backend: `jerney-frontend` Service, port 80

The ACM certificate is associated with the IngressClassParams resource.
The ALB terminates TLS and forwards traffic to the frontend Service.

**Live application:** <https://jerney.ifecloudevopsmaster.online>

## 📊 Monitoring and Observability

Monitoring is deployed independently from the application using a second
Argo CD Application named `monitoring` in the `argocd` namespace. It
deploys the `kube-prometheus-stack` Helm chart into the `monitoring`
namespace.

### Monitoring architecture

``` mermaid
flowchart TB
    subgraph CLUSTER["Amazon EKS cluster"]
      subgraph APP["jerney namespace"]
        FE[Frontend Pods]
        BE[Backend Pods]
        DB[PostgreSQL Pod]
      end
      subgraph MON["monitoring namespace"]
        KSM[kube-state-metrics]
        NE[Node Exporter DaemonSet]
        PROM[Prometheus]
        AM[Alertmanager]
        GRAF[Grafana]
        OP[Prometheus Operator]
      end
      NODES[EC2 worker nodes]
    end
    FE --> PROM
    BE --> PROM
    DB --> PROM
    KSM --> PROM
    NE --> PROM
    NODES --> NE
    OP --> PROM
    PROM --> GRAF
    PROM --> AM
    PROM -->|Metrics and rules| GRAF
```

### Monitoring components

  -----------------------------------------------------------------------
  Component                           Role
  ----------------------------------- -----------------------------------
  Prometheus                          Scrapes and stores time-series
                                      metrics

  Grafana                             Queries Prometheus and displays
                                      dashboards

  Alertmanager                        Handles alert routing and grouping

  Prometheus Operator                 Manages Prometheus-related
                                      Kubernetes resources

  kube-state-metrics                  Exposes metrics about Kubernetes
                                      objects and workload state

  Node Exporter                       Exposes host-level metrics from
                                      cluster nodes

  Metrics Server                      Supplies current resource metrics
                                      for Kubernetes metrics APIs and
                                      `kubectl top`
  -----------------------------------------------------------------------

The monitoring stack uses persistent EBS volumes:

  Claim            Requested capacity
  -------------- --------------------
  Prometheus                     10Gi
  Grafana                         5Gi
  Alertmanager                    2Gi

Prometheus retention is configured for seven days, with a configured
retention-size limit of 8GB. Grafana is configured with a Kubernetes
Secret named `grafana-admin` for its administrator credentials. Grafana
is exposed internally as a ClusterIP Service; it is not exposed publicly
through the Jerney application Ingress.

### Custom Grafana dashboard

A custom dashboard named **Jerney Application Monitoring** was created
with two panels:

1.  **Jerney CPU Usage by Pod** --- CPU consumption over time, grouped
    by Pod.
2.  **Jerney Memory Usage by Pod** --- memory working set over time,
    grouped by Pod.

The dashboard uses PromQL queries filtered to the `jerney` namespace.

CPU query:

``` promql
sum(
  rate(container_cpu_usage_seconds_total{
    namespace="jerney",
    container!="",
    image!=""
  }[5m])
) by (pod)
```

Memory query (MiB):

``` promql
sum(
  container_memory_working_set_bytes{
    namespace="jerney",
    container!="",
    image!=""
  }
) by (pod) / 1024 / 1024
```

### Access Grafana locally

Grafana is exposed through a temporary Kubernetes port-forward:

``` bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Then open:

``` text
http://localhost:3000
```

For a Linux shell session where the port-forward should continue while
the terminal is being used for documentation:

``` bash
nohup kubectl port-forward svc/monitoring-grafana \
  -n monitoring 3000:80 \
  > grafana-port-forward.log 2>&1 < /dev/null &
```

Check the process:

``` bash
pgrep -af 'kubectl port-forward.*monitoring-grafana'
```

Stop it by identifying the PID and terminating that process:

``` bash
kill <PID>
```

The background process still depends on the Linux environment and
Kubernetes access remaining available. It is not a permanent service.

> **Monitoring scope:** The implemented project includes metrics
> collection, Grafana dashboards, Alertmanager deployment and a custom
> CPU/memory dashboard. It does not claim a completed notification
> integration or centralized log platform such as Loki.

## 🧭 Repository Structure

The following is a logical overview of the project areas. Keep filenames
and subfolders aligned with the actual repository as it evolves.

``` text
Jerney/
├── .github/
│   └── workflows/
│       └── cicd.yaml
├── argocd/
│   ├── jerney.yaml
│   └── monitoring.yaml
├── deploy/
│   └── setup.sh
├── helm/
│   └── jerney/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── application resources
│           ├── storage resources
│           ├── network policies
│           └── ingress resources
├── terraform/
│   ├── Terraform configuration files
│   └── infrastructure modules and variables
├── frontend/
│   └── React + Vite application
├── backend/
│   └── Node.js API
├── database/
│   └── database initialization assets (if maintained here)
├── .gitignore
└── README.md
```

This tree is intentionally representative rather than an exhaustive file
listing. Adjust directory names in this section if the repository uses a
different Terraform, database or application source layout.

## 🛠️ Deployment Walkthrough

This section describes the high-level sequence used to deliver the
project.

### 1. Validate the application locally

The project was first brought up locally to validate the frontend,
backend and database integration. The `deploy/setup.sh` script in the
`deploy/` directory supports this local setup and testing workflow.

The local validation stage is supplementary to the main cloud
deployment.

### 2. Provision AWS infrastructure

Use Terraform to create the VPC, subnets, routing, gateways, EKS
cluster, Auto Mode configuration and supporting infrastructure.

Typical Terraform workflow:

``` bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
```

Use the actual Terraform working directory for these commands. Review
the plan before applying changes.

Configure `kubectl` for the EKS cluster:

``` bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name jerney-eks
```

Verify access:

``` bash
kubectl get nodes
kubectl get namespaces
```

### 3. Build and publish application images

The CI workflow builds the frontend and backend images and publishes
commit-SHA-tagged images to Docker Hub. Image publishing requires the
repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.

### 4. Deploy the application through Argo CD

Argo CD watches the application chart in Git. Once the CI workflow
updates the image tags in `helm/jerney/values.yaml`, Argo CD detects the
change and reconciles the `jerney` namespace.

Verify:

``` bash
kubectl get applications -n argocd
kubectl get pods -n jerney
kubectl get services -n jerney
kubectl get ingress -n jerney
```

### 5. Configure and verify HTTPS

The ACM certificate, ALB ingress class resources, Ingress and GoDaddy
DNS record make the application reachable through its HTTPS hostname.

Verify the Ingress and load balancer address:

``` bash
kubectl get ingress -n jerney
kubectl describe ingress jerney-ingress -n jerney
```

### 6. Deploy monitoring

The monitoring Argo CD Application deploys `kube-prometheus-stack` into
the `monitoring` namespace.

Verify:

``` bash
kubectl get applications -n argocd
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
kubectl get nodes
```

Access Grafana with port-forwarding and inspect the preinstalled
Kubernetes dashboards and the custom Jerney dashboard.

## 🧯 Challenges and Troubleshooting

The project involved troubleshooting across containerization, Kubernetes
storage, security contexts, CI/CD and infrastructure integration. The
following records the main issues encountered and the resolutions
applied.

### 1. Frontend returned `ERR_EMPTY_RESPONSE`

**Symptom:** The browser could not receive a response from the frontend
container.

**Cause:** Nginx was configured to listen on a different port from the
port expected by the container and Kubernetes configuration.

**Resolution:**

-   Updated Nginx to listen on port `8080`.
-   Aligned the frontend container port and Kubernetes probes with
    `8080`.
-   Kept the Kubernetes Service port at `80`, with `targetPort: 8080`.

**Lesson:** The application listener, container port, probe port and
Service target port must agree. The Service's external-facing port does
not have to be the same as the container listener.

### 2. PostgreSQL container failed during startup after security hardening

**Symptom:** The PostgreSQL Pod entered `CrashLoopBackOff`. The logs
showed permission-related failures during database initialization.

**Cause:** The container security context dropped capabilities required
by the official PostgreSQL entrypoint to prepare directory ownership and
permissions before switching to the `postgres` user.

**Resolution:**

The PostgreSQL container was configured to drop all capabilities and add
back only the capabilities required by the initialization process:

``` yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
    add:
      - CHOWN
      - FOWNER
      - DAC_OVERRIDE
      - SETUID
      - SETGID
```

The Pod retained `RuntimeDefault` seccomp. The database container was
not forced to start as non-root because the official entrypoint needs
initial privileges to prepare the data directory before dropping
privileges.

**Lesson:** Security hardening must account for the initialization
behavior of the actual container image. A blanket `drop: ALL` or
`runAsNonRoot` setting can break images that need controlled
initialization privileges.

### 3. PostgreSQL initialization failed because of `lost+found`

**Symptom:** PostgreSQL initialization failed when using the mounted EBS
volume.

**Cause:** A newly formatted Linux filesystem can contain a `lost+found`
directory at the root of the mount. PostgreSQL expects its data
directory to be empty or to contain a valid PostgreSQL cluster.

**Resolution:**

Configured PostgreSQL to use a dedicated subdirectory through `PGDATA`:

``` yaml
- name: PGDATA
  value: /var/lib/postgresql/data/pgdata
```

The volume remained mounted at `/var/lib/postgresql/data`.

**Lesson:** When a database image expects an empty data directory, mount
a dedicated subdirectory on a newly provisioned filesystem. Do not
delete filesystem recovery directories or destroy a persistent volume as
a first troubleshooting step.

### 4. Metrics API unavailable

**Symptom:** `kubectl top nodes` returned a Metrics API unavailable
error.

**Cause:** Metrics Server was not installed in the EKS cluster.

**Resolution:**

Installed the EKS managed `metrics-server` add-on through Terraform,
using a version compatible with the cluster:

``` hcl
cluster_addons = {
  metrics-server = {
    addon_version = "v0.9.1-eksbuild.4"

    resolve_conflicts_on_create = "OVERWRITE"
    resolve_conflicts_on_update = "PRESERVE"
  }
}
```

Verified the add-on and Pods, then confirmed that `kubectl top nodes`
and `kubectl top pods` worked.

**Lesson:** Metrics Server provides recent resource metrics for
Kubernetes APIs and autoscaling use cases. It is not a replacement for
Prometheus, which stores time-series metrics for historical analysis and
dashboards.

### 5. Monitoring workloads required additional compute capacity

**Symptom:** The original EKS cluster had one small worker node. After
deploying the monitoring stack, the cluster had two Ready nodes.

**Cause:** The monitoring stack introduced additional Pod resource
requests. The existing node did not have enough compatible allocatable
capacity for all workloads.

**Resolution:** EKS Auto Mode provisioned another node through the
configured NodePool, and the monitoring workloads became healthy.

**Lesson:** Kubernetes schedules using resource requests and node
allocatable capacity, not simply the current CPU and memory utilization
shown by `kubectl top`. Monitoring infrastructure consumes resources and
should be included in capacity and cost planning.

Useful commands:

``` bash
kubectl get nodes
kubectl top nodes
kubectl describe node <node-name>
kubectl get nodepools
kubectl get pods -A
```

### 6. GitHub Actions re-triggering after image tag updates

**Potential workflow loop:** The CI workflow updates
`helm/jerney/values.yaml` after publishing new images. If every
values-only commit triggered the entire pipeline, it could cause
unnecessary repeat runs.

**Resolution:** The push trigger ignores the Helm values file:

``` yaml
on:
  push:
    branches:
      - main
    paths-ignore:
      - 'helm/jerney/values.yaml'
      - '**.md'
```

Argo CD still detects the Helm values change and deploys the new image.

**Important behavior:** A push that includes both an ignored file and
another non-ignored file can still trigger the workflow. Changes to the
workflow file itself are not ignored.

### 7. Argo CD versus manual Kubernetes deployment

**Challenge:** A Helm-based deployment can be installed manually with
Helm, but the project uses Argo CD for GitOps.

**Resolution:** The Helm chart is referenced by an Argo CD Application.
Argo CD renders the chart and reconciles the cluster against the desired
state stored in Git. The CI pipeline updates image tags; it does not
directly deploy the application with `kubectl`.

**Lesson:** Helm packages and templates Kubernetes resources; Argo CD
continuously manages their deployment and synchronization. They solve
related but different problems.

### 8. HTTPS ingress integration

**Challenge:** Exposing the application securely required more than
creating a Kubernetes Ingress object.

**Resolution:** Configured the EKS Auto Mode ALB integration with:

-   `IngressClassParams` for internet-facing scheme, IP target type,
    IPv4 and ACM certificate.
-   `IngressClass` using controller `eks.amazonaws.com/alb`.
-   `Ingress` routing the application hostname to the frontend Service.
-   GoDaddy CNAME pointing the hostname to the provisioned ALB DNS name.
-   HTTP-to-HTTPS redirection.

**Lesson:** DNS, certificate validation, certificate region,
IngressClass, ALB settings, Service name and target port all need to
align.

### 9. Grafana query editor did not show the expected run button

**Symptom:** The Grafana Explore or visualization editor did not show a
button labelled exactly `Run query`.

**Resolution:** Used the interface's **Run queries** control after
switching the Prometheus query editor to **Code** mode.

**Lesson:** Grafana labels and placement can differ by version and by
whether the user is in Explore or the panel editor. The query editor's
Code mode is where PromQL can be entered directly.

## 🔍 Useful Operational Commands

### Cluster and NodePool

``` bash
kubectl get nodes
kubectl get nodepools
kubectl get nodeclaims
kubectl describe node <node-name>
kubectl top nodes
```

### Application workloads

``` bash
kubectl get all -n jerney
kubectl get pods -n jerney -o wide
kubectl describe pod <pod-name> -n jerney
kubectl logs <pod-name> -n jerney
kubectl logs <pod-name> -n jerney --previous
```

### Storage

``` bash
kubectl get storageclass
kubectl get pvc -n jerney
kubectl get pv
kubectl describe pvc db-data -n jerney
```

### Argo CD

``` bash
kubectl get applications -n argocd
kubectl describe application jerney -n argocd
kubectl describe application monitoring -n argocd
```

### Ingress and DNS

``` bash
kubectl get ingress -n jerney
kubectl describe ingress jerney-ingress -n jerney
kubectl get ingressclass
```

### Monitoring

``` bash
kubectl get pods -n monitoring
kubectl get pvc -n monitoring
kubectl top pods -n monitoring
```

### Logs and events

``` bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>
```

## 🔐 Security Considerations

The project incorporates security controls across infrastructure, build
and runtime layers:

-   **Infrastructure:** Terraform-managed network and EKS resources,
    private workload subnets, encrypted EBS volumes and EKS Secrets
    encryption.
-   **Source and dependencies:** CodeQL, Gitleaks and dependency
    vulnerability checks.
-   **Infrastructure configuration:** Checkov scanning of Terraform and
    supported deployment configuration.
-   **Container build:** Dockerfile linting and Trivy image scanning.
-   **Runtime:** Non-root/read-only filesystem and capability
    restrictions for application containers where compatible with the
    image; seccomp `RuntimeDefault`; disabled privilege escalation;
    resource requests and limits.
-   **Network:** Kubernetes NetworkPolicies to restrict backend and
    database ingress, subject to CNI policy enforcement.
-   **Secrets:** GitHub Actions secrets for Docker Hub credentials and
    Kubernetes Secret for database and Grafana credentials.
-   **Transport:** ACM-managed TLS certificate and HTTPS redirection at
    the ALB.

Security scans are useful controls, not proof that an application is
vulnerability-free. Findings should be reviewed, prioritized and
remediated. For a stronger production posture, consider image signing
and verification, policy enforcement, external secret management,
private administrative access, backup/restore testing and regular
patching.

## 💰 Cost and Reliability Considerations

This is a learning and demonstration environment with several real AWS
resources that can incur charges.

Potential cost sources include:

-   EKS cluster/control-plane charges.
-   EC2 nodes provisioned by EKS Auto Mode.
-   NAT Gateway hourly and data processing charges.
-   Application Load Balancer hourly and usage charges.
-   EBS volumes for PostgreSQL, Prometheus, Grafana and Alertmanager.
-   Public IPv4 addresses and data transfer where applicable.
-   CloudWatch log ingestion and retention.

The single NAT Gateway is a cost-saving design choice, not a
recommendation for every production environment. EKS Auto Mode can add
nodes when workloads need capacity; monitor NodePools, EC2 instances and
workload requests to prevent unexpected spend.

Before destroying infrastructure, back up important database data and
understand the `Retain` policy on persistent volumes. Deleting a
Kubernetes resource does not necessarily delete a retained EBS volume.

## 🎥 Project Demonstration Videos

Four demonstration recordings accompany the project. Add the actual
video links or repository-relative paths below before publishing the
README. The link targets are intentionally left as placeholders because
the final filenames and hosting locations have not been specified.

  ----------------------------------------------------------------------------------
  Demo                    What it should          Video
                          demonstrate             
  ----------------------- ----------------------- ----------------------------------
  🏗️ Infrastructure Demo  Terraform, VPC, EKS,    `[Add infrastructure demo link]`
                          EKS Auto Mode,          
                          NodePools and AWS       
                          resources               

  ⚙️ CI Demo              GitHub Actions          `[Add CI demo link]`
                          triggers, tests,        
                          security scans, image   
                          build, SBOM and Docker  
                          Hub publishing          

  🚀 CD Demo              Helm chart, Argo CD     `[Add CD demo link]`
                          synchronization,        
                          Kubernetes rollout, ALB 
                          ingress and HTTPS       
                          application access      

  📊 Monitoring &         Prometheus, Grafana,    `[Add monitoring demo link]`
  Observability Demo      Kubernetes dashboards   
                          and custom Jerney       
                          CPU/memory panels       
  ----------------------------------------------------------------------------------

If the videos are stored in the repository, consider placing them in a
dedicated `docs/demos/` folder or hosting them externally and linking to
them. Large video files are often better hosted outside Git history.

## 🧠 Key DevSecOps Concepts Demonstrated

  -----------------------------------------------------------------------
  Concept                             How it is applied
  ----------------------------------- -----------------------------------
  Infrastructure as Code              Terraform provisions AWS
                                      infrastructure

  Containerization                    Frontend and backend are packaged
                                      as Docker images

  Orchestration                       Kubernetes Deployments, Services,
                                      Secrets, PVCs and NetworkPolicies

  Elastic compute                     EKS Auto Mode provisions node
                                      capacity based on scheduling needs

  Package management                  Helm templates and packages the
                                      application resources

  Continuous Integration              GitHub Actions validates code and
                                      builds artifacts

  DevSecOps                           Security scanning integrated into
                                      the delivery pipeline

  Software supply chain               SBOM generation and commit-SHA
                                      image tagging

  Container registry                  Docker Hub stores versioned
                                      application images

  GitOps                              Argo CD reconciles the cluster from
                                      Git

  Ingress and TLS                     AWS ALB, ACM and DNS expose the
                                      application securely

  Observability                       Prometheus collects metrics and
                                      Grafana visualizes them
  -----------------------------------------------------------------------

## 🚧 Potential Future Enhancements

These are possible next steps, not components claimed as completed in
this implementation:

-   Integrate AWS Secrets Manager with External Secrets Operator.
-   Add database backup, restore and recovery testing.
-   Add application-level Prometheus instrumentation for Node.js
    business and request metrics.
-   Configure actionable Alertmanager notification receivers and test
    alert delivery.
-   Introduce centralized log aggregation with Loki and Grafana Alloy.
-   Add image signing, provenance attestations and admission-time image
    verification.
-   Add staging and production environments with controlled promotion of
    the same immutable image digest.
-   Add policy-as-code enforcement and runtime threat detection.
-   Add external synthetic availability checks and service-level
    objectives.
-   Review multi-AZ resilience, NAT design, capacity limits and cost
    budgets before production use.

## ✅ Final Result

The Jerney project demonstrates an end-to-end DevSecOps delivery
workflow:

**Code → CI and security checks → Container images → Docker Hub → Helm
configuration update → Argo CD GitOps sync → Amazon EKS Auto Mode → AWS
ALB and HTTPS → Prometheus and Grafana monitoring.**

The result is a repeatable, version-controlled deployment platform with
infrastructure automation, container orchestration, security checks,
GitOps delivery, persistent storage, secure ingress and operational
metrics.

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}Built as an end-to-end DevSecOps
implementation.`</strong>`{=html}`<br/>`{=html} ☁️ Infrastructure · 📦
Containers · 🔐 Security · 🔄 GitOps · 📊 Observability
```{=html}
</p>
```
