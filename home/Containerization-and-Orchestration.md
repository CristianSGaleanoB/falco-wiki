# Containerization and Orchestration

## 1. Overview

The Backend and Frontend are packaged as independent Docker images and run alongside PostgreSQL through Docker Compose. Images are published to the GitLab Container Registry of each project.

This stage was validated with Docker on a single host (Docker Desktop, Docker 29.6.2, Compose v5.3.1).

## 2. Images

| Component | Base image | Internal port | Command |
|---|---|---|---|
| Backend | `node:20.19-alpine` | 3000 | `npm start` |
| Frontend (build stage) | `node:20-alpine` | n/a | `npm run build` |
| Frontend (runtime stage) | `nginx:alpine` | 80 | `nginx -g "daemon off;"` |

- **Backend:** installs production dependencies only, with `npm ci --omit=dev`.
- **Frontend:** uses a multi-stage build. The final image holds only `dist/` and `nginx-spa.conf`, which routes SPA paths to `index.html`.
- **`.dockerignore`:** excludes `node_modules`, `.git`, tests, and local environment and credential files, so they never reach a published image.

## 3. Local orchestration

`infrastructure/docker-compose.yml`, in the `infrastructure` repository, defines three services:

| Service | Image | Published port | Persistence | Depends on |
|---|---|---|---|---|
| `db` | `postgres:16-alpine` | none | `db-data` volume | n/a |
| `backend` | `.../falco/backend` | `3000:3000` | `backend-uploads` volume | `db` being `healthy` |
| `frontend` | `.../falco/frontend` | `8080:80` | none | `backend` |

PostgreSQL is not published to the host. Only the Backend reaches it, over the internal Compose network.

The database is initialized with the Backend's versioned scripts, mounted into `/docker-entrypoint-initdb.d`:

1. `src/scripts/types.sql`: extension and enum types.
2. `src/scripts/qatu_db_tables.sql`: tables.

These scripts run only when the data volume is empty.

## 4. Running the stack

The three repositories must be cloned as sibling folders.

```sh
cd infrastructure/infrastructure
sh scripts/generate-dev-env.sh
IMAGE_TAG=actividad-2-entrega docker compose up -d --build
docker compose ps
```

The generated `.env` file is not versioned. `env.example` lists the expected variables.

## 5. Publishing to the Container Registry

| Image | Tags | Commit on `main` | Registry |
|---|---|---|---|
| `registry.gitlab.com/jala-university1/cohort-3/es.cssa-366.ga.t2.26.m3/sb/falco/backend` | `actividad-2-entrega`, `2911904` | `2911904` | [Backend registry](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/container_registry) |
| `registry.gitlab.com/jala-university1/cohort-3/es.cssa-366.ga.t2.26.m3/sb/falco/frontend` | `actividad-2-entrega`, `e527928` | `e527928` | [Frontend registry](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/container_registry) |

Each image carries two tags: the Git tag of the delivery and the short hash of the commit it was built from, so the code inside every image can be traced.

```sh
docker login registry.gitlab.com
docker push <image>:actividad-2-entrega
docker push <image>:<short-hash>
```

The registry URL is lowercase because Docker does not allow uppercase image names, even though the GitLab project path has uppercase characters.

## 6. Local MicroK8s lab (week 4)

The lab migrated the frontend, backend, PostgreSQL, and Mosquitto to a single-node MicroK8s cluster. Kompose converted the Compose file as an initial exercise; its output required adjustments because it did not generate a database Service and could not transfer the host SQL mounts directly. The infrastructure branch contains adapted manifests and a local deployment script; integration into `main` is pending.

The script builds the frontend and backend from the sibling repositories, imports their images into MicroK8s, and creates the SQL ConfigMap and Secrets before applying the resources. It preserves existing Secrets and stops if the database PVC already exists but its password Secret is missing. Firebase web configuration is supplied at build time; the Admin credential is supplied separately and is not committed.

The frontend and backend use NodePort Services on ports 30080 and 30300. PostgreSQL and Mosquitto use internal ClusterIP Services. The two PVCs store database data and backend uploads. Hostpath storage is appropriate for this single-node lab, not a production storage guarantee or a backup.

In the observed VM, all four Pods reached `1/1 Running`, both PVCs were `Bound`, the backend root returned HTTP 200 with the API identity, and the frontend opened in a Windows browser through an SSH tunnel. These checks do not establish login, MQTT messaging, or long-term availability. The first rollout timed out. After a VM reboot, cluster components recovered and the resources became ready without rerunning the script.

The MQTT broker accepts anonymous connections within the cluster and has no configured TLS or ACLs. This is a lab-only configuration. Kubernetes Secrets are not encrypted merely because their values are base64 encoded; encryption at rest and access controls must be configured and verified separately.
