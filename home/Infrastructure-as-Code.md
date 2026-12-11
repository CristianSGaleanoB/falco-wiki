# Infrastructure as Code (Terraform on MicroK8s)

## 1. Overview
The Qatu stack (PostgreSQL, Mosquitto, Backend, and Frontend) is deployed to the MicroK8s cluster exclusively through Terraform. The configuration lives in the `infrastructure` repository under `infrastructure/terraform` and is applied only by the CI/CD pipeline.

| Item | Value |
|------|-------|
| Terraform version | 1.9.8 |
| Providers | `hashicorp/kubernetes` 2.38.0, `hashicorp/random` 3.9.1 |
| Target | MicroK8s cluster, namespace `qatu` |
| State backend | GitLab-managed Terraform HTTP state `microk8s` |

## 2. Managed Resources
All resources use the native `kubernetes_*_v1` resource types instead of applying raw YAML manifests.

| Kind | Resources |
|------|-----------|
| Namespace | `qatu` |
| Deployments | `db`, `mosquitto`, `backend`, `frontend` |
| HorizontalPodAutoscalers | `backend` (1 to 5 replicas), `frontend` (1 to 4 replicas), both at 60% of the CPU request |
| Services | `frontend` (NodePort 30080), `backend` (NodePort 30300), `db` (ClusterIP), `mosquitto` (ClusterIP) |
| PersistentVolumeClaims | `postgres-data` (2Gi), `backend-uploads` (1Gi) |
| ConfigMaps | `db-init` (SQL initialization scripts), `frontend-proxy` (Nginx configuration that forwards `/api` and `/uploads` to the Backend), `mosquitto-config` |
| Secrets | `db-credentials` (generated with `random_password`), `firebase-admin`, `gitlab-registry` (image pull secret) |

The Backend Deployment includes:
* An init container that waits until PostgreSQL accepts connections before the application starts.
* Readiness and liveness probes.
* CPU and memory requests and limits.

## 3. Input Variables

| Variable | Purpose | Validation |
|----------|---------|------------|
| `backend_image`, `backend_image_tag` | Backend image repository and tag | Tag must be a valid OCI tag |
| `frontend_image`, `frontend_image_tag` | Frontend image repository and tag | Tag must be a valid OCI tag |
| NodePort variables | Exposed ports for Frontend and Backend | Range 30000-32767 |
| `autoscaling` | Minimum and maximum replicas and CPU target of the Backend and the Frontend | Minimum at least 1, maximum not below the minimum, positive CPU target |
| Storage sizes | PVC sizes for the database and uploads | - |
| Database name and user | PostgreSQL settings | - |
| `kubeconfig` | Path to the cluster credentials | - |

## 4. Outputs

| Output | Example value |
|--------|---------------|
| `node_ip` | Read from the `kubernetes_nodes` data source |
| `frontend_url` | `http://172.20.68.103:30080` |
| `backend_url` | `http://172.20.68.103:30300` |
| `api_via_frontend_url` | `http://172.20.68.103:30080/api/categories` |
| `services` | Type, cluster IP, and ports of each Service |
| Deployed images and tags | Image and tag currently deployed for Backend and Frontend |
| `deployments` | Deployed workloads |

The image tag outputs are also used by the pipeline to resolve the tag of the application that did not trigger the deployment (see [CI/CD Pipeline](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/CI-CD)).

## 5. State Management
The state is stored in the GitLab-managed Terraform HTTP backend under the name `microk8s`. Pipeline jobs authenticate with the CI job token, so no long-lived credentials are stored, and GitLab provides state locking and version history.

## 6. Adoption of Existing Resources
The `qatu` namespace and its resources had previously been created with `kubectl`. They were brought under Terraform management with `import` blocks instead of being destroyed and recreated. The adoption plan was:

```
Plan: 16 to import, 2 to add, 16 to change, 0 to destroy.
```

No resource was destroyed, so the database volume and uploaded files were kept. Once the import was applied, the `import` blocks were removed from the configuration.

## 7. Operating Rule
No manual `kubectl apply` is allowed against the cluster. Every infrastructure or image change goes through a commit and the pipeline, which keeps the Terraform state as the single source of truth and avoids configuration drift.
