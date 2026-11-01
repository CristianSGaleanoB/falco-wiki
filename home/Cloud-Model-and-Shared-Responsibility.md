## 1. Applied Cloud Service Models
The Qatu platform employs a hybrid combination of cloud delivery models to maximize operational efficiency, cost management, and security:

* Infrastructure as a Service (IaaS): Utilized in the private cloud environment that provides virtual compute instances, physical hypervisors, and software-defined networks hosting the Kubernetes cluster nodes and storage volumes.
* Platform as a Service (PaaS): Utilized via the managed Kubernetes cluster (which abstracts the underlying control plane, etcd state machine, and node orchestration) and the managed PostgreSQL database instance, eliminating the burden of operating database operating system patches.
* Software as a Service (SaaS): Utilized through Google Cloud Firebase Authentication for user identity lifecycle, token verification, and password security, alongside GitLab SaaS for distributed source control, automated CI/CD runners, and the Container Registry.

## 2. Shared Responsibility Matrix

The following matrix delineates operational boundaries between third-party service providers and the engineering team (Squad Falco):

| Layer / Functional Domain | Provider Responsibility | Squad Falco Responsibility |
|---|---|---|
| Physical Data Center & Hardware | Physical perimeter security, power cooling, rack maintenance, and bare-metal server integrity. | None. |
| Hypervisor & Virtual Network | Hypervisor patching, physical switch management, and core backbone connectivity. | None. |
| Kubernetes Control Plane | API server availability, etcd clustering, backups, and master node vulnerability patches. | Namespace allocation, resource quotas, manifest authoring, and cluster access policies. |
| Managed Database (PostgreSQL) | Database engine provisioning, OS patching, compute scaling, and hardware snapshots. | Table schema design, database indexing, query optimization, logical data backups, and credential management. |
| Identity Provider (Firebase IAM) | Identity API uptime, password hashing algorithm security, and key rotation. | Client token handling, session timeout controls, and backend role-based access validation. |
| CI/CD & Registry (GitLab) | Platform availability, pipeline runner orchestration, and container image storage. | Pipeline workflow definitions in gitlab-ci.yml, build validation rules, secret injection, and image tagging. |
| Containers & Microservices | None. | Authoring hardened Dockerfiles, enforcing non-root container runtimes, and configuring HPA scaling policies. |
| Application & Network Security | None. | Authoring Kubernetes NetworkPolicies (Zero Trust), managing Kubernetes Secrets, and defining Ingress TLS rules. |
| Application Code & Business Logic | None. | Writing, maintaining, testing, and debugging the Qatu frontend and backend source code. |

## 3. Operational Conclusion
Under this shared responsibility structure, Squad Falco is entirely relieved of physical data center maintenance and low-level virtualization tasks. Engineering capacity is completely directed toward Infrastructure as Code (Terraform), container hardening, network microsegmentation, and high-availability application delivery.
