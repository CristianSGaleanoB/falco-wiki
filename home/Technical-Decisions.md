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
