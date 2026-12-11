# CI/CD Pipeline

## 1. Overview
The Backend and Frontend pipelines validate, build, test, and publish container images, then trigger the `infrastructure` pipeline, which plans, applies, and verifies the deployment on MicroK8s with Terraform.

```mermaid
flowchart LR
  subgraph App["backend / frontend"]
    A[check] --> B[build] --> C[test] --> D[publish] --> E[plan trigger]
  end
  subgraph Infra["infrastructure"]
    F[check] --> G[plan:terraform] --> I[deploy:terraform] --> J[verify:deployment]
  end
  E -- "BACKEND_IMAGE_TAG / FRONTEND_IMAGE_TAG" --> F
  I --> K[(MicroK8s namespace qatu)]
```

## 2. Application Pipelines (Backend and Frontend)

| Stage | Jobs |
|-------|------|
| check | `node --check` on JavaScript sources, `hadolint` on the Dockerfile |
| build | Docker image build tagged with the short commit SHA |
| test | Jest unit tests and image smoke tests. Backend: entrypoint, no development dependencies, port 3000. Frontend: `nginx -t` and the SPA is served |
| publish | Push to the GitLab Container Registry with tags `<short-sha>` and `latest`, only on `main` or tags |
| plan | Multi-project trigger of the `infrastructure` pipeline passing `BACKEND_IMAGE_TAG` or `FRONTEND_IMAGE_TAG` |

## 3. Infrastructure Pipeline

| Stage | Job | Description |
|-------|-----|-------------|
| check | Static checks | `terraform fmt`, `terraform validate` and `terraform test` (autoscaling rules, without a cluster), `tflint`, `shellcheck`, Ansible syntax check, `docker compose config`, `nginx -t` |
| plan | `plan:terraform` | Resolves the tag that was not sent from the Terraform outputs stored in state. Saves `plan.txt` and the resolved tags as a dotenv artifact |
| deploy | `deploy:terraform` | Automatic on `main` after a successful plan. Runs `terraform apply` with the planned tags |
| verify | `verify:deployment` | Runs `scripts/verify.sh` |

`scripts/verify.sh` checks:
* `kubectl rollout status` for every Deployment.
* All pods are `Running` and `Ready`.
* Deployed images match the planned tags.
* Service types are the expected ones.
* HTTP 200 from the Frontend, the Backend, and `/api/categories`.
* Each HPA reads CPU metrics and has the planned limits.

## 4. Runners
Project runners are installed on the MicroK8s host:
* Shell executor with tag `microk8s` for `plan:terraform`, `deploy:terraform`, and `verify:deployment`, because the cluster API is only reachable from the host.
* Docker executor for the remaining jobs.

Two pipeline variables select the target cluster, so each cluster keeps its own runner and Terraform state:

| Variable | Default | Purpose |
|----------|---------|---------|
| `CLUSTER_RUNNER_TAG` | `microk8s` | Runner that reaches the cluster |
| `TF_STATE_NAME` | `microk8s` | Terraform state, environment, and deployment lock |

## 5. Evidence

### Week 5: Terraform deployment

| Item | ID | Result |
|------|----|--------|
| Infrastructure pipeline | 3130226441 | Passed |
| `plan:terraform` | 18473378892 | Passed |
| `deploy:terraform` | 18473378893 | Passed |
| `verify:deployment` | 18473378894 | Passed |

### Week 7: autoscaling

| Item | ID | Result |
|------|----|--------|
| CI pipeline of the merge request | 3183468453 | Passed |
| CD pipeline on `main` | 3183484347 | Passed |
| `plan:terraform` | 18867425149 | Passed |
| `deploy:terraform` | 18867425150 | Passed |
| `verify:deployment` | 18867425151 | Passed |

The load test on that deployment is documented in [Laboratorio 7](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/LABS/LAB-07-Kubernetes-Autoscaling).
