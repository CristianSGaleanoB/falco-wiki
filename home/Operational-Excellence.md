# Operational Excellence

## 1. Context
This page reflects on the Week 5 work using the Operational Excellence pillar of the AWS Well-Architected Framework.

## 2. Principles Applied
* **Operations as code:** The whole MicroK8s deployment is defined in Terraform and executed by pipelines. No manual `kubectl apply` is used.
* **Small, frequent, reversible changes:** Each commit produces an image tagged with its short SHA. Rolling back means deploying a previous tag through the same pipeline.
* **Traceability:** Every deployment can be followed from commit to image tag to Terraform plan to running pods.
* **Automated verification:** `verify:deployment` checks rollouts, pod readiness, deployed images, Service types, and HTTP responses after every apply.
* **Controlled release:** Deployments on `main` require manual approval after the plan is reviewed.
* **Learning from failures:** Each issue found during the week led to a concrete change in the pipeline or in the operating practice.

## 3. Lessons Learned

| Issue | Change |
|-------|--------|
| The group's CI minutes quota was exhausted | Self-hosted project runners were installed on the MicroK8s host |
| With an empty Terraform state, `terraform output -raw` printed a warning that was taken as the image tag | Outputs are now read with `terraform output -json` and parsed with `jq` |
| Verification failed on `/api/` because it has no handler and returns 404 | Verification now checks `/api/categories`, which also exercises PostgreSQL |
| The WSL virtual machine went idle and stopped running jobs | The VM is kept alive while pipelines run |
| Registry pulls required credentials | Pulls use the short-lived `CI_JOB_TOKEN` instead of stored credentials |
