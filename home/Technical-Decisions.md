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

### ADR 10: Native Terraform Kubernetes Resources Instead of Applying YAML
* Context: The stack was previously deployed to MicroK8s by applying YAML manifests with `kubectl`.
* Evaluated Alternative: Applying the existing YAML files from Terraform through a manifest resource or a `kubectl` provider.
* Decision: Define every object with the native `kubernetes_*_v1` resources of the `hashicorp/kubernetes` provider.
* Technical Justification: Native resources are validated by the provider, show attribute-level differences in `terraform plan`, and can reference variables, generated secrets, and other resources directly.

### ADR 11: GitLab-Managed Terraform HTTP State
* Context: The Terraform state must be shared by pipeline jobs and protected against concurrent changes.
* Evaluated Alternative: Local state files on the runner host or committed to the repository.
* Decision: Store the state in the GitLab-managed HTTP backend under the name `microk8s`, authenticated with the CI job token.
* Technical Justification: Provides locking and version history, keeps the state out of Git, and requires no additional credentials.

### ADR 12: Self-Hosted Runners on the MicroK8s Host
* Context: The cluster API is private, and the group's shared CI minutes quota was exhausted.
* Evaluated Alternative: GitLab shared runners with the cluster API exposed to the internet.
* Decision: Register project runners on the MicroK8s host: a shell executor tagged `microk8s` for plan, deploy, and verify jobs, and a Docker executor for the other jobs.
* Technical Justification: The cluster API stays private and pipelines no longer depend on the shared minutes quota.

### ADR 13: Short Commit SHA as Image Tag Passed Through a Multi-Project Trigger
* Context: Each deployment must be traceable to a specific commit, while usually only one application changes per pipeline.
* Evaluated Alternative: Deploying the `latest` tag for both applications.
* Decision: Tag images with the short commit SHA and pass it to the `infrastructure` pipeline as `BACKEND_IMAGE_TAG` or `FRONTEND_IMAGE_TAG`. The tag that is not sent is read from the Terraform outputs stored in state.
* Technical Justification: Deployments are reproducible and traceable, and the application that did not change keeps its current version.

### ADR 14: Registry Pulls With a Short-Lived Job Token and Re-Planning With Planned Tags
* Context: The cluster must pull private images, and the deploy job must apply exactly what was reviewed in the plan.
* Evaluated Alternative: A stored registry access token, and resolving the tags again at deploy time.
* Decision: Create the `gitlab-registry` pull secret from the short-lived `CI_JOB_TOKEN`. The deploy job re-plans and applies with the tags saved by the plan job in a dotenv artifact.
* Technical Justification: No long-lived registry credentials are stored, and the applied tags always match the approved plan.

### ADR 15: Adopting kubectl-Created Resources With Import Blocks
* Context: The `qatu` namespace and its resources already existed, created with `kubectl`, and held database data and uploads.
* Evaluated Alternative: Deleting the namespace and recreating everything with Terraform.
* Decision: Use Terraform `import` blocks to adopt the existing resources (16 imported, 2 added, 16 changed, 0 destroyed) and remove the blocks after the apply.
* Technical Justification: The resources came under Terraform management without data loss.

### ADR 16: Manual Approval for Deployments on main
* Status: Superseded by ADR 19.
* Context: Applying infrastructure changes affects the running environment.
* Evaluated Alternative: Applying automatically after every successful plan.
* Decision: `deploy:terraform` is a manual job on `main` linked to the `microk8s` environment.
* Technical Justification: A team member reviews the plan before it is applied, and the environment keeps a history of deployments.

### ADR 17: CPU-Based HPA That Owns the Replica Count
* Context: The Frontend and the Backend must scale with the load, and Terraform also manages their Deployments.
* Evaluated Alternative: Scaling on memory, or keeping a fixed `replicas` value in Terraform.
* Decision: Define one `autoscaling/v2` HPA per stateless service at 60% of its CPU request, and leave `replicas` out of both Deployments.
* Technical Justification: CPU follows the request rate of both services, while a Node.js process does not reliably return memory when the load ends. With a single owner of the replica count, `terraform apply` does not undo a scaling decision.

### ADR 18: Reusing Nginx Connections to the Backend
* Context: The first load test returned 502 for 2.5% of the requests. Nginx opened one connection per request and ran out of ports (`Address not available`).
* Evaluated Alternative: Adding more Frontend replicas.
* Decision: Keep idle connections to the Backend open and recycle each one after 100 requests.
* Technical Justification: More replicas only delay the exhaustion. Reuse removes it, and recycling spreads the traffic to the pods that the HPA adds. The load tests on MicroK8s and k3s then finished without errors.

### ADR 19: Automatic Deployment on main
* Context: Week 7 requires the pipeline to apply Terraform changes automatically. ADR 16 required a manual step.
* Evaluated Alternative: Keeping the manual approval.
* Decision: `deploy:terraform` starts automatically on `main` after a successful plan.
* Technical Justification: The review takes place in the merge request, where CI must pass. After the deployment, `verify:deployment` checks the result.

### ADR 20: Disposable k3s Cluster for Local Validation
* Context: Every team member must be able to reproduce the deployment and the load test, on any operating system.
* Evaluated Alternative: Installing MicroK8s, Terraform, kubectl, and k6 on each computer.
* Decision: Run k3s in a Docker container and the tools in another one, applying the same Terraform configuration with its own state.
* Technical Justification: Only Docker and Bash are required, k3s already includes metrics-server, and the shared cluster and its state are never involved.
