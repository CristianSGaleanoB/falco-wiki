
## 1. Project Coverage and Core Purpose
The project focuses on the comprehensive extension of the Qatu digital marketplace platform to satisfy modern systems administration, cloud infrastructure, operational resilience, and security engineering standards. The initiative encompasses container packaging optimization, automated lifecycle management through Continuous Integration and Continuous Delivery (CI/CD) pipelines, declarative provisioning via Infrastructure as Code (IaC), elastic orchestration in Kubernetes clusters with Horizontal Pod Autoscaling (HPA), and full-stack observability.

## 2. Project Boundaries
* Focus on Systems and Infrastructure Operations: Primary engineering efforts target cloud deployment architecture, system availability, automation, and security hardening.
* Preservation of Business Domain Logic: The inherited application logic (user management, merchant onboarding, product catalog, reviews, and real-time chat) is preserved and adapted to the cloud-native ecosystem without redesigning core commercial domains from scratch.
* Execution Environments: The operational scope covers two clearly defined orchestration stages: a local development cluster powered by MicroK8s and an enterprise production cluster powered by managed Kubernetes in a private cloud.

## 3. Fundamental Assumptions
* Continuous availability of private cloud infrastructure with virtualization capabilities to host Kubernetes master and worker nodes.
* Uninterrupted network access to critical external dependencies: a remote PostgreSQL relational database and the Google Cloud Firebase Authentication service.
* Availability of GitLab SaaS for version control, automated CI/CD Runners, and container artifact hosting in the GitLab Container Registry.
* Adequate network connectivity and bandwidth between cluster nodes, client browsers, and external managed services.

## 4. Explicit Exclusions
* Development or integration of real financial banking gateways with live monetary transactions is excluded.
* Rewriting the frontend in third-party client frameworks (such as React, Angular, or Vue) is excluded; the native Vanilla JavaScript SPA architecture is strictly maintained.
* Structural database schema migrations away from relational models or towards distributed NoSQL databases outside PostgreSQL are out of scope.
* External legal, tax, or formal regulatory compliance audits (such as PCI-DSS or statutory GDPR certifications) are not included within the academic timeframe.
