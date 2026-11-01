## 1. Overview
The project builds directly upon the Online Marketplace system developed during the previous capstone cycle. To maximize the return on existing engineering and focus the team on advanced cloud administration, containerization, and orchestration, a systematic review was conducted to classify inherited components into reused, adapted, and discarded assets.

## 2. Reused Components
* Backend Business Logic: The RESTful API built with Node.js 20 and Express 5 is preserved intact, retaining its Clean Architecture design, decoupled application use cases, domain entities, and JSON:API v1.0 standard compliance.
* Relational Persistence Layer: Sequelize models and PostgreSQL schema definitions (users, stores, categories, products, ratings, seller requests, and chat messages) were imported without structural alterations.
* Frontend Web Client: The Vanilla JavaScript Single Page Application (SPA) with its custom reactive MVVM architecture, client-side History API router, and design token CSS framework.
* Core Integration Clients: The Firebase Web Auth client and Firebase Admin SDK for identity verification, alongside the MQTT library for real-time messaging.
* Automated Unit Test Suites: Existing functional test suites implemented in Jest for both frontend and backend modules.

## 3. Adapted Components
* Dockerfile Packaging: Container definitions were refactored into optimized multi-stage builds for the frontend (using Node 20 for asset compilation and an ultra-lightweight Nginx Alpine image for production serving) and production-only dependency installations for the backend.
* Network and Ingress Routing: Nginx reverse proxy configurations and Mosquitto broker parameters were modified to ensure reliable service discovery across both local bridge networks and Kubernetes internal service endpoints.
* Frontend Proxy Configuration: The Vite development server proxy and production Nginx SPA configurations were standardized to target consistent API routes without hardcoded local hostnames.

## 4. Discarded Components
* Inherited GitLab Deployment Pipelines: Legacy deployment jobs that triggered automated releases against legacy namespaces were removed to prevent accidental deployments and replaced with a clean validation baseline.
* Operational Inventories and Hardcoded Secrets: Static IP addresses, production jump-hosts, and plaintext credentials found in legacy Ansible inventory files were eliminated in favor of templated definitions and protected pipeline variables.
* Exclusive Production Reliance on Docker Compose: Docker Compose was discarded as a production deployment target, demoting it strictly to local development and paving the way for native Kubernetes orchestration.

## 5. Technical Justification
Reusing the stable business baseline allows Squad Falco to allocate full engineering bandwidth toward achieving the four core pillars: Terraform IaC, automated CI/CD rollouts, dynamic Kubernetes autoscaling (HPA), and distributed observability. Adapting packaging and discarding legacy deployment scripts guarantees a clean, secure, and reproducible cloud-native foundation.