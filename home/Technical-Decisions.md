# Technical Decisions (Architecture Decision Records)

## 1. Overview
This document serves as a living Architecture Decision Record (ADR) repository for the Qatu platform. It formally records critical design and operational choices made during the project lifecycle, documenting technical context, evaluated alternatives, decisions made, and their corresponding justifications.

---

## 2. Architecture Decision Records Log

### ADR 01: Adoption of Clean Architecture in the Backend
* Context: The marketplace REST API requires high maintainability, strict separation of concerns, and ease of automated testing across complex business domains (users, merchant stores, products, reviews, and messaging).
* Evaluated Alternative: Traditional Model-View-Controller (MVC) architecture tightly coupling Sequelize queries and database transactions directly inside Express route controllers.
* Decision: Implement Clean Architecture structured into four concentric layers (Domain, Application, Infrastructure, Interfaces).
* Technical Justification: Decouples business rules from the underlying HTTP framework and database engine. Allows use cases to be tested in complete isolation using Jest with mocked repository interfaces, guaranteeing long-term maintainability.

### ADR 02: Custom Reactive MVVM Framework in the Frontend
* Context: The client interface requires dynamic single-page navigation, reactive state management, and role-based route protection without introducing heavy client runtime overhead.
* Evaluated Alternative: Adopting third-party SPA frameworks such as React, Angular, or Vue.js.
* Decision: Build a native Vanilla JavaScript (ES Modules) framework implementing the Model-View-ViewModel (MVVM) pattern with an HTML5 History API router, template-based views, and reactive observable viewmodels.
* Technical Justification: Completely eliminates third-party runtime library weight, produces exceptionally compact build bundles via Vite, minimizes browser memory consumption, and reinforces fundamental software engineering design patterns.

### ADR 03: Adoption of MQTT Protocol for Real-Time Communication
* Context: Buyers and sellers require real-time instant messaging associated with specific marketplace products.
* Evaluated Alternative: Raw WebSocket connections managed directly within the Express server instance or periodic client-side HTTP polling.
* Decision: Deploy an independent Eclipse Mosquitto broker implementing the MQTT protocol, supporting TCP connections from the backend on port 1883 and WebSocket connections from web browsers on port 9001.
* Technical Justification: The topic-based Publish/Subscribe model scales horizontally with ease, offloads concurrent connection state management from the Express API, and ensures reliable message delivery across distributed clients.

### ADR 04: Standardizing on Terraform as the Exclusive IaC Tool
* Context: The platform requires reproducible, automated, and auditable infrastructure provisioning across both local MicroK8s and enterprise managed Kubernetes clusters.
* Evaluated Alternative: Imperative Bash scripts executing kubectl commands, or Ansible playbooks utilizing Kubernetes modules.
* Decision: Author and standardize all Kubernetes infrastructure definitions using Terraform and its official Kubernetes and Helm providers.
* Technical Justification: Terraform enforces a declarative paradigm, tracks infrastructure state natively, provides automated configuration drift detection, and generates auditable execution plans (terraform plan) prior to applying changes in live environments.

### ADR 05: Progressive Transition from Docker Compose to Kubernetes with HPA
* Context: The inherited system operated using standalone containers defined in Docker Compose and updated via Ansible Blue-Green scripts.
* Evaluated Alternative: Maintaining the Docker Compose Blue-Green topology as the permanent production deployment architecture.
* Decision: Restrict Docker Compose usage strictly to local microservice development and transition the primary production architecture to Kubernetes (MicroK8s in early phases, managed Kubernetes in late phases) enhanced with Horizontal Pod Autoscalers (HPA).
* Technical Justification: Kubernetes provides self-healing pod recovery, zero-downtime rolling updates, native ingress routing, and dynamic pod autoscaling based on live resource metrics, capabilities that cannot be natively matched by Docker Compose without custom external tooling.

### ADR 06: Slim, Reproducible Application Images
* Context: The Backend and Frontend must be published as container images that can be deployed later on Kubernetes.
* Evaluated Alternative: Floating base image tags, installing development dependencies, and serving the Frontend with the Vite development server.
* Decision: Pin the Backend to `node:20.19-alpine` with `npm ci --omit=dev`, and build the Frontend in multiple stages so the final image is `nginx:alpine` serving only static files. Local environment and credential files are excluded through `.dockerignore`.
* Technical Justification: The pinned version matches the CI pipeline, final images carry no build tooling or development dependencies, and published images cannot include local secrets.

### ADR 07: Centralized Compose Stack with Versioned Database Initialization
* Context: The Backend cannot start without PostgreSQL, and the `purchases` table has no Sequelize model, so `sequelize.sync` alone fails at startup. The inherited Frontend compose file depends on missing certificates and unresolvable hostnames.
* Evaluated Alternative: One compose file per application, an external database, or changing application code to add the missing model.
* Decision: Define `db`, `backend`, and `frontend` in a single `docker-compose.yml` in the `infrastructure` repository, and initialize PostgreSQL by mounting the Backend's versioned SQL scripts into `/docker-entrypoint-initdb.d`.
* Technical Justification: The whole stack is declared in one place and reuses the schema already versioned with the application, without changing application behavior. PostgreSQL is not published to the host, which reduces its exposure.

### ADR 08: Restart Policy, Named Volumes, and Unversioned Environment Files
* Context: Containers must recover from process failures and keep data when recreated, and sensitive values must stay out of Git.
* Evaluated Alternative: No restart policy, data stored in the container layer, and values written directly into the compose file.
* Decision: Use `restart: unless-stopped`, named volumes for database data and uploads, and an unversioned `.env` file documented by `env.example`. `DB_SSL` is left unset because the application enables SSL for any non-empty value, including `false`.
* Technical Justification: Services recover automatically while manual stops are respected, data outlives containers, and secrets are kept out of the repositories.

### ADR 09: Traceable Image Tags and Manual Publication
* Context: Each published image must be traceable to a specific commit on `main`.
* Evaluated Alternative: Using only the `latest` tag, or adding a CI/CD publication job at this stage.
* Decision: Publish each image with the delivery tag `actividad-2-entrega` and the short hash of its commit, using the Docker CLI against the GitLab Container Registry.
* Technical Justification: The delivery tag identifies the submission and the hash identifies the exact source. Manual publication is sufficient at this stage, and the same tags can be produced by CI/CD later.

### ADR 10: Adapted Kompose Output for the Local MicroK8s Lab
* Context: The week 4 lab requires a local Kubernetes deployment starting from the existing Compose configuration. Kompose generated initial manifests, but did not create the database Service or reproduce the local SQL file mounts.
* Evaluated alternative: Apply the generated files unchanged.
* Decision: Review and adapt the generated structure, provide an internal Service for PostgreSQL, initialize its empty volume from the versioned SQL files, and expose frontend and backend with NodePort. Use local image builds for this lab.
* Technical justification: The backend requires a reachable database and initialized schema. Separate Services provide stable names while Pods are replaced; PVCs retain database data and uploads. The local test confirmed the Pods and PVCs reached ready/bound states and the frontend and backend responded, but did not verify all application features.
* Limitations: Firebase credentials are supplied separately. The lab script does not encrypt the source credential or Kubernetes datastore. Mosquitto allows anonymous internal connections and is not suitable for production. Ingress, real-time messaging, high availability, and autoscaling were not validated in this deployment.
