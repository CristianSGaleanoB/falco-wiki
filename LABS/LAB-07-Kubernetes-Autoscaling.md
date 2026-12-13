# Laboratorio 7: despliegue y autoescalado de Qatu

## Objetivo y estado

Desplegar el frontend y el backend de Qatu en Kubernetes con Terraform, escalar ambos servicios de forma automática según el uso de CPU y automatizar la validación y el despliegue con CI/CD.

**Estado:** implementado, integrado en `main` y validado con una prueba de carga. El clúster es local (MicroK8s), y la misma configuración se probó también en k3s.

| Repositorio | Commit en `main` | Etiqueta |
| --- | --- | --- |
| [Frontend](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/tree/actividad-7-entrega) | `0c93de8f` | `actividad-7-entrega` |
| [Backend](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/tree/actividad-7-entrega) | `fad98f98` | `actividad-7-entrega` |
| [Infraestructura](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/tree/actividad-7-entrega) | `0ed355a7` | `actividad-7-entrega` |

La [guía paso a paso](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/docs/lab-07-autoescalado.md) se integró en `main` después de la etiqueta, en el commit `82336609` de Infraestructura. Solo añade documentación.

## Cómo funciona el autoescalado

```mermaid
flowchart LR
  U[Usuarios o k6] --> FS[Service frontend<br/>NodePort 30080]
  FS --> F[Pods frontend<br/>1 a 4]
  F -->|/api, /uploads| BS[Service backend]
  BS --> B[Pods backend<br/>1 a 5]
  B --> DB[(PostgreSQL)]
  M[metrics-server] -.->|CPU de cada pod| H1[HPA frontend]
  M -.->|CPU de cada pod| H2[HPA backend]
  H1 -->|cambia las réplicas| F
  H2 -->|cambia las réplicas| B
```

Un HorizontalPodAutoscaler (HPA) compara la CPU que consumen los pods con un objetivo y cambia el número de réplicas. metrics-server mide ese consumo. El cálculo es `réplicas deseadas = réplicas actuales × (uso actual / objetivo)`, redondeado hacia arriba y limitado por el mínimo y el máximo.

| Servicio | Réplicas | CPU solicitada por pod | Objetivo |
| --- | --- | --- | --- |
| `frontend` | 1 a 4 | 50m | 60 % (30m) |
| `backend` | 1 a 5 | 100m | 60 % (60m) |

- **Crecimiento:** sin espera, con un máximo de 2 pods nuevos cada 15 segundos.
- **Reducción:** 60 segundos por debajo del objetivo y después 1 pod cada 15 segundos. La espera evita eliminar pods durante una pausa breve del tráfico.
- **Servicios con estado:** PostgreSQL y Mosquitto se mantienen en una réplica.

La definición está en [`autoscaling.tf`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/actividad-7-entrega/infrastructure/terraform/autoscaling.tf) y los límites, en la variable `autoscaling` de [`variables.tf`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/actividad-7-entrega/infrastructure/terraform/variables.tf).

## Reproducirlo en cualquier equipo

La [guía paso a paso](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/docs/lab-07-autoescalado.md) explica qué hace cada pieza y cómo levantarlo desde cero. Ofrece dos caminos:

| Camino | Qué hace | Necesita |
| --- | --- | --- |
| A. Clúster local | Crea un clúster k3s desechable dentro de Docker y aplica la misma configuración de Terraform, con un estado propio | Docker, Bash (en Windows, Git Bash) y acceso a los repositorios |
| B. Runner propio | Instala MicroK8s y un runner en WSL2, y despliega desde el pipeline de GitLab | Lo anterior, más WSL2 y rol Maintainer en `infrastructure` |

Las imágenes del camino A se descargan del registro con `docker login registry.gitlab.com` y un token `read_registry`, o se construyen en el equipo a partir de los repositorios. Con imágenes construidas así, la página y el catálogo funcionan, pero el inicio de sesión no, porque no llevan la configuración real de Firebase.

```bash
git clone -b actividad-7-entrega https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure.git
cd infrastructure
bash infrastructure/local/qatu-local.sh up      # crea el clúster, despliega y verifica
bash infrastructure/local/qatu-local.sh test    # ejecuta la prueba de carga
bash infrastructure/local/qatu-local.sh down    # elimina todo
```

1. `up` tarda unos 5 minutos y termina con `Deployment verified: all checks passed.` El frontend queda en <http://localhost:30080>.
2. `test` tarda unos 6 minutos. Para ver los pods aparecer y desaparecer, se abre otra terminal:

   ```bash
   bash infrastructure/local/qatu-local.sh kubectl -n qatu get hpa,pods
   ```

3. Los resultados quedan en `infrastructure/load-tests/results`: `hpa.csv` (CPU y réplicas), `k6.txt` (peticiones y latencia) y `events.txt` (decisiones del HPA).

Las opciones y los errores frecuentes están en [`infrastructure/local/README.md`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/infrastructure/local/README.md).

## Prueba de carga

[`hpa.js`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/actividad-7-entrega/infrastructure/load-tests/hpa.js) usa k6 para simular visitantes. Cada visita abre una conexión nueva, carga la página y consulta cinco veces `/api/categories`, que lee PostgreSQL. La carga sube a 60 usuarios en 30 segundos, se mantiene 3 minutos y baja en 15 segundos.

[`run.sh`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/actividad-7-entrega/infrastructure/load-tests/run.sh) ejecuta la carga, registra ambos HPA cada 10 segundos y espera a que vuelvan al mínimo. La prueba falla si hay un 1 % o más de peticiones con error, o si algún servicio no supera su mínimo.

### Resultado sobre el despliegue del pipeline

![CPU y réplicas durante la prueba de carga](uploads/7a1f0c4e9b2d4c58a6e37d10f5b8c977/escalado.png)

| Momento | Hora | CPU backend | Pods backend | CPU frontend | Pods frontend |
| --- | --- | --- | --- | --- | --- |
| Inicio | 19:56:14 | 1 % | 1 | 2 % | 1 |
| Primera decisión del HPA | 19:56:57 | 596 % | 1 (pide 3) | 214 % | 1 (pide 3) |
| Máximo de réplicas listas | 19:57:20 | 821 % | 5 | 396 % | 4 |
| Fin de la carga | 20:00:17 | 271 % | 5 | 141 % | 4 |
| Primera reducción | 20:01:46 | 1 % | 4 | 2 % | 3 |
| Vuelta al mínimo | 20:02:52 | 1 % | 1 | 2 % | 1 |

| Medida de k6 | Valor |
| --- | --- |
| Peticiones | 228.714 (950 por segundo) |
| Peticiones con error | 0 (0,00 %) |
| Latencia media | 3,15 ms |
| Latencia p95 | 8,89 ms |
| Latencia máxima | 1,38 s |

En el pico, `kubectl -n qatu get hpa` mostró ambos servicios en su máximo:

```
NAME       REFERENCE             TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
backend    Deployment/backend    cpu: 453%/60%   1         5         5          4m39s
frontend   Deployment/frontend   cpu: 191%/60%   1         4         4          4m39s
```

### Comparación entre clústeres

| Clúster | Peticiones | Errores | Backend | Frontend |
| --- | --- | --- | --- | --- |
| MicroK8s 1.32, desplegado por el pipeline | 228.714 | 0 | 1 → 5 → 1 | 1 → 4 → 1 |
| k3s 1.32 en Docker, desplegado con `qatu-local.sh` | 217.410 | 0 | 1 → 5 → 1 | 1 → 4 → 1 |
| k3s 1.32 en Docker, desde clones limpios e imágenes construidas en el equipo (11/12/2026) | 230.214 | 0 | 1 → 5 → 1 | 1 → 4 → 1 |
| MicroK8s 1.35 en WSL2, desplegado por el [pipeline 3187713068](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/pipelines/3187713068) (12/12/2026) | 138.546 | 0 | 1 → 5 → 1 | 1 → 4 → 1 |

La última fila sigue el camino A de la guía sin acceso al registro. El despliegue y su verificación tardaron 5 min 11 s, y la prueba de carga registró una latencia p95 de 6,87 ms.

## Análisis

- **El crecimiento es rápido.** Pasaron 23 segundos desde la primera decisión del HPA hasta tener todas las réplicas listas. El retraso previo se debe a que metrics-server publica la CPU por intervalos, no en tiempo real.
- **El reparto funciona.** Al añadir réplicas, la CPU media del backend bajó de 1032 % a cerca de 300 % con la misma cantidad de usuarios.
- **La carga superó el máximo configurado.** Con 5 y 4 réplicas, la CPU siguió por encima del 60 %: el HPA habría pedido más pods. No hubo errores porque los pods pueden usar más CPU de la solicitada mientras el nodo tenga capacidad libre. Con una carga mayor habría que subir `max_replicas` o añadir nodos.
- **La reducción es prudente.** El último pod sobrante se retiró 2 minutos y 35 segundos después de terminar la carga, sin errores.
- **La latencia máxima aparece de forma puntual.** El p95 fue de 8,89 ms, mientras que el máximo llegó a 1,38 s.

### Cuello de botella encontrado con la carga

En la primera prueba, el 2,5 % de las peticiones falló con `502`. El registro de nginx mostró la causa:

```
connect() to 10.152.183.131:3000 failed (99: Address not available) while connecting to upstream
```

nginx abría una conexión nueva hacia el backend por cada petición y el pod agotaba sus puertos de salida. Añadir réplicas del backend no lo resolvía. La solución fue reutilizar las conexiones (`keepalive`) y renovarlas cada 100 peticiones, para que el tráfico llegue también a los pods que añade el HPA. Con este cambio, las pruebas sobre MicroK8s y k3s terminaron sin errores.

## CI/CD

| Etapa | Qué comprueba o hace | Evidencia |
| --- | --- | --- |
| CI | Formato, validación y pruebas de Terraform sin clúster, incluida la configuración de los HPA | [Pipeline 3183468453](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/pipelines/3183468453) |
| CD | `plan:terraform`, `deploy:terraform` automático y `verify:deployment` | [Pipeline 3183484347](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/pipelines/3183484347) |

Las pruebas de [`autoscaling.tftest.hcl`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/actividad-7-entrega/infrastructure/terraform/tests/autoscaling.tftest.hcl) fallan si un HPA deja de usar la CPU, si un contenedor escalado no solicita CPU o si los límites son incoherentes. Después del despliegue, `verify:deployment` confirma que cada HPA lee métricas reales y tiene los límites planificados.

![Pipeline de CD en main](uploads/7a1f0c4e9b2d4c58a6e37d10f5b8c977/pipeline-cd.png)

![Verificación del despliegue y de los HPA](uploads/7a1f0c4e9b2d4c58a6e37d10f5b8c977/job-verify.jpg)

![Pipeline de CI](uploads/7a1f0c4e9b2d4c58a6e37d10f5b8c977/pipeline-ci.png)

## Frontend en el navegador

![Frontend de Qatu servido por el clúster](uploads/7a1f0c4e9b2d4c58a6e37d10f5b8c977/frontend.png)

## Requisitos para otro clúster

- El clúster debe ofrecer métricas de recursos. En MicroK8s: `microk8s enable metrics-server`.
- Los pods del backend comparten el volumen de archivos subidos, que es `ReadWriteOnce`. Funciona en un nodo; con varios nodos hace falta un volumen `ReadWriteMany`.

## Más información

- [Guía paso a paso del laboratorio](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/docs/lab-07-autoescalado.md)
- [System Architecture](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/System-Architecture)
- [CI/CD Pipeline](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/CI-CD)
- [Technical Decisions, ADR 17 a 20](https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Technical-Decisions)
- [Documentación oficial del HPA de Kubernetes](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)

La fila de MicroK8s 1.35 corresponde a un segundo clúster, con `metrics-server` habilitado minutos antes de la prueba. El backend llegó al 1164 % de CPU con un pod y el HPA lo llevó a 5 réplicas en menos de 47 segundos; con 5 réplicas se mantuvo cerca del 540 %. La latencia p95 fue de 139 ms, mayor que en el primer clúster porque este nodo tiene menos CPU libre. Bajo carga hubo intervalos sin métricas (`FailedGetResourceMetric`, CPU `<unknown>`); en ellos el HPA conservó las réplicas actuales, por lo que la vuelta al mínimo del backend tardó unos 3 min 40 s. `metrics-server` debe formar parte del aprovisionamiento del clúster, no habilitarse junto con la prueba.
