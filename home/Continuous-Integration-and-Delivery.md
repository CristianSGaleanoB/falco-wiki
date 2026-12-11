## 1. General CI/CD Approach
The Continuous Integration and Continuous Delivery strategy in Qatu ensures that every code change is automatically validated, packaged, tested, and staged for release without manual interventions. Implemented natively through GitLab CI/CD, the workflow enforces quality gates and auditable deployment history across all subsystems.

## 2. Four-Stage Pipeline Architecture
Each of the three repositories (backend, frontend, infrastructure) establishes an independent .gitlab-ci.yml file structured around four sequential stages:

* Stage 1: Check (Static Code Validation):
  - Performs syntax validation without code execution (using Node.js syntax checks for JavaScript files and Ansible syntax checks for infrastructure playbooks).
  - Catches typos and structural syntax errors before triggering resource-intensive builds.
* Stage 2: Build (Packaging and Dry-Runs):
  - In Backend: Executes an npm pack dry-run to ensure package metadata, lockfile integrity, and declared dependencies resolve properly.
  - In Frontend: Compiles client assets using Vite build, generating the production dist directory and persisting it as a versioned job artifact.
  - In Infrastructure: Validates Docker Compose file syntax and environment variable references in quiet validation mode.
* Stage 3: Test (Automated Verification):
  - Executes unit and integration test suites using Jest in both backend and frontend.
  - In Infrastructure, verifies the syntactic validity of Nginx proxy configurations by executing configuration tests inside a temporary Nginx container.
* Stage 4: Deploy (Controlled Deployment):
  - In the initial baseline (Week 1), this stage is intentionally disabled or restricted to manual invocation as a safety safeguard against legacy environments.

## 3. Pipeline Evolution Across Course Milestones
The CI/CD pipeline expands progressively across development weeks:

### Week 1: Safe Validation Baseline
Strict quality gates ensuring that the inherited codebase builds cleanly and passes all syntax and unit tests without external side effects.

### Weeks 2 and 3: Automated Container Publishing
Introduction of Docker build stages that construct optimized production images and publish them directly to the GitLab Container Registry tagged with Git commit SHAs and release versions.

### Week 5: Infrastructure as Code Integration (MicroK8s)
Pipelines incorporate declarative infrastructure jobs:
* terraform plan: Executes automatically when the Backend or Frontend pipeline publishes a new image, printing an infrastructure change summary for team review.
* terraform apply: Executes on main after manual approval, provisioning and reconciling Kubernetes resources, followed by an automated deployment verification. See [CI/CD Pipeline](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/CI-CD) for details.

### Week 7: Autoscaling Validation and Automatic Deployment
* CI runs `terraform test` without a cluster to validate the autoscaling configuration before the merge.
* CD applies the plan automatically on `main`.
* After each deployment, the pipeline verifies the rollout, the HTTP endpoints, and that each HPA reads CPU metrics. A failed check fails the pipeline.
