# Reliability

Applied reflection on running containers in an On-Premises environment, based on the Reliability pillar of the Well-Architected Framework.

## 1. What happens if a container stops or its process fails?

A container lives as long as its main process does: when the process ends, the container ends with it. What happens next depends on the restart policy.

The services use `restart: unless-stopped`, so Docker starts them again unless they were stopped on purpose.

**Test performed:** `SIGTERM` was sent to the Backend's main process. The container restarted on its own (`RestartCount` went from 0 to 1) and the API answered HTTP 200 again.

A restart policy does not fix the cause of a failure. During validation, the Backend exited at startup because a database table was missing. The result was a restart loop: 11 restarts in about 2 minutes, during which the container intermittently appeared as `running`.

The practical conclusion is that **`running` does not mean the service works**. The final validation therefore also checked `RestartCount` and the HTTP response, after a 2-minute window.

## 2. Why do separate Backend and Frontend containers improve reliability?

- **Fault isolation:** during the restart loop above, the Frontend stayed up and kept answering HTTP 200, with 0 restarts.
- **Independent resources and processes:** each component has its own process, filesystem, and lifecycle.
- **Independent deployment:** each image is versioned and can be replaced or rolled back without rebuilding the other.
- **Independent scaling:** each component can run a different number of replicas according to its load.
- **Smaller blast radius for changes:** a Frontend update does not restart the Backend.

Separation does not remove the functional dependency: if the Backend is down, the Frontend still loads, but operations that need the API fail.

## 3. Reliability limitations at this stage

| Limitation | Consequence |
|---|---|
| Single host | If the host or its disk fails, the whole system goes down |
| One replica per service | Every restart or update causes an interruption |
| No load balancing or failover | No other instance can take the traffic |
| PostgreSQL in one container, with no replica or backups | Local volumes do not protect against losing the host |
| Healthcheck only on `db` | Docker cannot detect a Backend or Frontend that stopped responding while its process is alive |
| `depends_on` only applies at startup | If the database fails later, Compose does not coordinate recovery |
| Backend exits if the database is unavailable at startup | It relies on restarts to recover |
| No monitoring or alerting | Failures are detected manually |
| Schema synchronization at startup (`sequelize.sync`) | A schema error prevents the application from starting |

## 4. What can Kubernetes solve?

| Need | Mechanism |
|---|---|
| Restart failed containers | Continuous Pod reconciliation and `restartPolicy` |
| Detect unresponsive services | `livenessProbe` |
| Keep traffic away from instances that are not ready | `readinessProbe` and Services |
| Keep several replicas running | Deployments and ReplicaSets |
| Tolerate a node failure | Rescheduling Pods onto other nodes |
| Update without downtime and roll back | Rolling updates and `kubectl rollout undo` |
| Internal discovery and load balancing | Services and cluster DNS |
| Keep configuration out of the image | ConfigMaps and Secrets |
| Decouple storage from the Pod | PersistentVolumes and PersistentVolumeClaims |
| Scale according to load | HorizontalPodAutoscaler |

Kubernetes does not solve everything on its own. A single-node cluster still has its host as a single point of failure, and tolerating a node failure requires more than one node. PostgreSQL high availability and backups also need their own strategy.
