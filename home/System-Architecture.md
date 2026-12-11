## 1. Logical Architecture
The Qatu application is structured into decoupled logical layers communicating through standardized networking protocols:

* Presentation Layer (Frontend): A lightweight Single Page Application (SPA) developed in modern Vanilla JavaScript (ES Modules) using a custom reactive MVVM pattern. Features a client-side History API router with route guards for authenticated and administrative pages. Interacts with the backend via HTTP/REST and establishes a persistent WebSocket connection for real-time chat.
* Mediation and Ingress Layer (API Gateway / Reverse Proxy): An Nginx reverse proxy serving as the single point of entry on ports 80 and 443. It resolves root requests to the static frontend client and routes requests prefixed with /api to the backend service.
* Business Logic Layer (Backend API): A modular Node.js 20 and Express 5 service structured under Clean Architecture. Concurrently isolates Domain models (Sequelize entities), Application use cases, Infrastructure adapters, and Interfaces delivering responses formatted to the JSON:API v1.0 standard.
* Supporting Services and Persistence:
  - Relational Database: PostgreSQL instance providing multi-schema support and encrypted SSL transport.
  - Message Broker: Eclipse Mosquitto broker providing Publish/Subscribe messaging over TCP and WebSockets.
  - Identity Provider: Firebase Authentication providing secure user registration, token issuance, and credential validation.

### Complete End-to-End System Architecture Diagram

```mermaid
flowchart TD
    subgraph ClientLayer ["Client Layer"]
        Browser["User Web Browser"]
        SPA["Vanilla JS SPA (Custom MVVM Framework)"]
        FirebaseAuth["Firebase Web Auth SDK"]
        MQTTClient["MQTT WebSocket Client"]
        Browser --> SPA
        Browser --> FirebaseAuth
        Browser --> MQTTClient
    end

    subgraph IngressLayer ["Ingress and Gateway Layer"]
        Ingress["Nginx Reverse Proxy and Ingress Controller (Ports 80 and 443)"]
    end

    subgraph FrontendApp ["Frontend Application Service"]
        FE_Pods["Nginx Alpine Static SPA Pods (nginx-spa.conf fallback routing)"]
    end

    subgraph BackendApp ["Backend API Service (Clean Architecture)"]
        direction TB
        Interfaces["Interfaces Layer (REST Controllers, Joi Validation, JSON:API Serializers)"]
        Application["Application Layer (Use Cases and Repository Interfaces)"]
        Domain["Domain Layer (Sequelize Models: User, Store, Product, Message)"]
        Infra["Infrastructure Layer (Sequelize Database Connector and MQTT Client)"]
        Interfaces --> Application
        Application --> Domain
        Application --> Infra
    end

    subgraph SupportingServices ["Supporting and Persistence Services"]
        Postgres[("PostgreSQL Database (Multi-schema and SSL encryption)")]
        Mosquitto["Eclipse Mosquitto Broker (TCP 1883 and WebSockets 9001)"]
        FirebaseCloud["Google Cloud Firebase Auth (Identity and Token Verification)"]
    end

    subgraph ObservabilityStack ["Full-Stack Observability and Monitoring"]
        direction TB
        OTel["OpenTelemetry Collector (Distributed Tracing)"]
        Prometheus["Prometheus Server (Metrics Collection and Scraping)"]
        Loki["Grafana Loki (Centralized Log Aggregation)"]
        Grafana["Grafana Dashboards (Unified Health and Performance Panels)"]
        Alertmanager["Prometheus Alertmanager (Teams Webhooks and Email Alerts)"]

        Prometheus --> Grafana
        Loki --> Grafana
        OTel --> Grafana
        Prometheus --> Alertmanager
    end

    SPA -->|HTTP and HTTPS requests| Ingress
    MQTTClient -.->|WebSocket connection on port 9001| Mosquitto
    FirebaseAuth -.->|Token verification| FirebaseCloud

    Ingress -->|Path: /| FE_Pods
    Ingress -->|Path: /api| Interfaces

    Infra -->|TCP port 1883| Mosquitto
    Infra -->|SQL queries with SSL| Postgres
    Interfaces -.->|Token validation| FirebaseCloud

    FE_Pods -.->|Traces and telemetry| OTel
    BackendApp -.->|Traces and telemetry| OTel
    BackendApp -.->|Standard output logs| Loki
    BackendApp -.->|Metrics scraping| Prometheus
```

---

## 2. Deployment Architecture Evolution

The operational infrastructure evolves across three strategic milestones:

### Deployment Architecture Evolution Diagram

```mermaid
flowchart TD
    subgraph Phase1 ["Phase 1: Local Blue-Green Deployment (Weeks 1 and 2)"]
        direction TB
        P1_Shared["Shared Services (Nginx Reverse Proxy, Mosquitto MQTT, SonarQube)"]
        P1_Blue["BLUE Environment (Frontend:80 and Backend:3000)"]
        P1_Green["GREEN Environment (Frontend:80 and Backend:3000)"]
        P1_Ansible["Ansible Playbook (deploy-blue-green.yml)"]
        
        P1_Shared -->|Active Traffic via app.conf| P1_Blue
        P1_Shared -.->|Standby Deployment Target| P1_Green
        P1_Ansible -->|Hot reload and upstream switch| P1_Shared
    end

    subgraph Phase2 ["Phase 2: Local Kubernetes via MicroK8s (Weeks 3 and 4)"]
        direction TB
        P2_Ingress["MicroK8s Ingress Controller (Host and Path Ingress Rules)"]
        P2_Namespace["Namespace: qatu-dev"]
        P2_Services["Kubernetes Services (ClusterIP and NodePort)"]
        P2_Deployments["Deployments (Frontend and Backend Pod Replicas)"]
        P2_Config["ConfigMaps and Secrets (Environment Variables and Keys)"]

        P2_Ingress --> P2_Services
        P2_Services --> P2_Deployments
        P2_Config -.-> P2_Deployments
    end

    subgraph Phase3 ["Phase 3: Managed Cloud Kubernetes and Autoscaling (Weeks 5 to 7)"]
        direction TB
        P3_LB["Cloud Load Balancer and Ingress Gateway (TLS Termination)"]
        P3_ZeroTrust["Zero Trust NetworkPolicies (Pod Microsegmentation)"]
        P3_FE_Deploy["Frontend Deployment (Nginx Alpine SPA Pods)"]
        P3_BE_Deploy["Backend Deployment (Express API Pods)"]
        P3_HPA["Horizontal Pod Autoscaler - HPA (Frontend 1 to 4, Backend 1 to 5 Replicas on CPU)"]
        P3_Obs["Observability Stack (Prometheus, Loki, OpenTelemetry, Grafana)"]

        P3_LB --> P3_ZeroTrust
        P3_ZeroTrust --> P3_FE_Deploy
        P3_ZeroTrust --> P3_BE_Deploy
        P3_HPA -.->|Dynamic Autoscaling| P3_FE_Deploy
        P3_HPA -.->|Dynamic Autoscaling| P3_BE_Deploy
        P3_Obs -.->|Metrics and Log Scraping| P3_BE_Deploy
    end

    Phase1 ==>|Migration to Native Manifests| Phase2
    Phase2 ==>|Terraform Automation and HPA Integration| Phase3
```

---

## 3. Deployment Phases Detail

### Phase 1: Local Blue-Green Baseline (Weeks 1 and 2)
* Frontend and Backend services run within containerized Docker instances connected via an internal bridge network (qatu-net).
* Employs a shared environment (Nginx proxy, Mosquitto MQTT, SonarQube) alongside two identical application stacks: Blue and Green.
* Traffic routing and atomic switches are managed through Ansible playbooks that dynamically update the Nginx upstream configuration and perform hot reloads without downtime.

### Phase 2: Local Kubernetes Migration via MicroK8s (Weeks 3 and 4)
* Services transition away from Docker Compose to native Kubernetes declarative manifests.
* Workloads are organized using standard Kubernetes objects: Namespaces for isolation, Deployments for pod lifecycle management, Services (ClusterIP and NodePort) for internal and external network exposure, and ConfigMaps and Secrets for environment parameters.
* The built-in MicroK8s Ingress controller replaces static host proxies, handling routing declaratively.

### Phase 3: Cloud-Native Managed Kubernetes Architecture (Weeks 5 to 7)
* Reproducible and fully automated deployment on an enterprise managed Kubernetes cluster provisioned via Terraform.
* Dynamic autoscaling powered by Horizontal Pod Autoscaler (HPA), dynamically adjusting frontend and backend pod replicas based on CPU utilization. See section 4.
* Full-stack distributed observability (OpenTelemetry, Prometheus, Grafana, and Loki) alongside Zero Trust network policies (NetworkPolicies) for pod-level microsegmentation.

---

## 4. Autoscaling Architecture (Week 7)

The current implementation runs on a single-node MicroK8s cluster. Terraform manages every object shown here.

```mermaid
flowchart LR
  U[Users] --> FS[Service frontend, NodePort 30080]
  FS --> F[Frontend pods, 1 to 4]
  F -->|/api and /uploads, reused connections| BS[Service backend]
  BS --> B[Backend pods, 1 to 5]
  B --> DB[(PostgreSQL, 1 pod)]
  B --> MQ[Mosquitto, 1 pod]
  MS[metrics-server] -.->|CPU usage| H1[HPA frontend]
  MS -.->|CPU usage| H2[HPA backend]
  H1 -->|replica count| F
  H2 -->|replica count| B
```

* The HPAs target 60% of the CPU request: 100m for the Backend and 50m for the Frontend.
* Stateless services scale. PostgreSQL and Mosquitto hold state and keep one replica.
* The Backend replicas share the `ReadWriteOnce` uploads volume, which requires them to run on the same node. A multi-node cluster needs a `ReadWriteMany` volume.
* The measured behavior under load is documented in [Laboratorio 7](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/LABS/LAB-07-Kubernetes-Autoscaling).
