# Laboratorio 6: observabilidad de Qatu

## Objetivo y estado

Preparar una solución reproducible de observabilidad para Qatu en MicroK8s que permita consultar métricas, registros, trazas y alertas. La instrumentación, el stack y el dashboard se validaron en un clúster MicroK8s local; la integración en `main` sigue pendiente.

## Reparto de trabajo

| Persona | Responsabilidad técnica | Entregable |
| --- | --- | --- |
| 1. Cristian | Instrumentación de frontend y backend y base Terraform del stack. | Código, configuración reproducible, pruebas y guía de ejecución. |
| 2. Victor R | Dashboards y consultas de métricas y logs. | Paneles versionados, consultas y explicación de interpretación con datos de prueba. |
| 3. Facundo V | Alertas, notificación y automatización de pruebas. | Regla, receptor real o simulado y pruebas de activación y recuperación. |
| 4 Zaid | Ejecución aislada y validación integral. | Resultados del despliegue y capturas de métricas, logs, traza completa y notificación. |

Cada persona documentará su contribución en la Wiki; el equipo integrará las evidencias y el PDF. Las personas 2 y 3 pueden trabajar con contratos y datos de prueba en paralelo, y la persona 4 puede preparar el entorno en paralelo. La ejecución integral requiere una versión ejecutable integrada.

## Base de la semana 5

La implementación parte de las siguientes referencias de `main`:

- [Frontend: `dddb6f482c9b154a86573b767b0911ac52e2fede`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/commit/dddb6f482c9b154a86573b767b0911ac52e2fede).
- [Backend: `c5d624d66103084941fac053b89def71451ba390`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/commit/c5d624d66103084941fac053b89def71451ba390).
- [Infraestructura: `78197e17b1f742e67922500d214f905321d35e2f`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/commit/78197e17b1f742e67922500d214f905321d35e2f).

## Instrumentación y despliegue de observabilidad de Qatu

Instrumentamos el frontend y el backend para emitir métricas, logs estructurados y trazas distribuidas, y preparamos con Terraform el stack que recibe esas señales en MicroK8s. El trabajo está en la rama `feature/observability-week6` de los tres repositorios:

- [Frontend: `f76aafa37e6bc5becc27d09c54fe19b8c803fee1`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/commit/f76aafa37e6bc5becc27d09c54fe19b8c803fee1).
- [Backend: `e94f780c6b0adfb54e7a7c6cd70765934201d088`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/commit/e94f780c6b0adfb54e7a7c6cd70765934201d088).
- [Infraestructura: `8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/commit/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9).

### Señales emitidas por cada repositorio

| Repositorio | Instrumentación y decisión |
| --- | --- |
| Frontend | El trazado del navegador está desactivado por defecto. Se activa sin recompilar cuando el servidor publica `/qatu-observability-config.json` con `{"tracingEnabled":true}`. Con el trazado activo, cada `fetch` a `/api` del mismo origen lleva un encabezado W3C `traceparent`, y los spans se envían por lotes a `POST /otel/v1/traces` con el servicio `qatu-frontend` ([`src/services/api/apiTelemetry.js`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/blob/f76aafa37e6bc5becc27d09c54fe19b8c803fee1/src/services/api/apiTelemetry.js), [`src/services/api/apiClient.js`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/blob/f76aafa37e6bc5becc27d09c54fe19b8c803fee1/src/services/api/apiClient.js)). Los spans solo guardan método, código de estado y un tipo de fallo genérico; no guardan URL, encabezados, cuerpos ni credenciales. |
| Backend | Un middleware registra `http_requests_total` y el histograma `http_request_duration_seconds` con las etiquetas `method`, `route` y `status_code`. La ruta se guarda como plantilla de Express para evitar una serie por cada URL. Las métricas se publican en un listener separado (`OBSERVABILITY_METRICS_PORT=9464`), nunca en el puerto de la API. Cada solicitud escribe un evento JSON `http_request` con `trace_id` y `span_id`. Con `OTEL_EXPORTER_OTLP_ENDPOINT`, el backend continúa la traza recibida en `traceparent` y la exporta como `qatu-backend` ([`http.js`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/blob/e94f780c6b0adfb54e7a7c6cd70765934201d088/src/infrastructure/observability/http.js), [`tracing.js`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/blob/e94f780c6b0adfb54e7a7c6cd70765934201d088/src/infrastructure/observability/tracing.js)). |
| Infraestructura | La raíz [`infrastructure/terraform/observability`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/tree/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9/infrastructure/terraform/observability) despliega Prometheus, Grafana, Loki, Alloy, Tempo, OpenTelemetry Collector, Alertmanager y un receptor de notificaciones simulado en el namespace `observability`. El [overlay de Kustomize](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/tree/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9/infrastructure/observability/qatu-overlay) ([`deploy-local.sh`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9/infrastructure/k8s/deploy-local.sh) `... --observability`) habilita en Qatu el listener de métricas, el servicio interno `backend-metrics:9464`, el envío OTLP del backend y la ruta de Nginx `/otel/v1/traces` hacia el Collector. |

### Recorrido de una traza

1. El navegador llama a `/api/...`; el frontend crea un span y añade `traceparent`.
2. Nginx reenvía la solicitud a Express. El backend crea un span hijo con el mismo `trace_id`, actualiza sus métricas y escribe el evento JSON.
3. El navegador envía su span a `/otel/v1/traces` y el backend envía el suyo al Collector; el Collector los entrega a Tempo.

### Decisiones de despliegue con Terraform

- **Estado aislado:** la raíz usa un backend `local` y no lee el estado del clúster compartido. Cada persona indica su propia ruta de estado al ejecutar `terraform init`.
- **Clúster local obligatorio:** el proveedor solo acepta un kubeconfig con un único contexto `qatu-observability-local` y un endpoint de loopback (`127.0.0.1` o `localhost`). Así se evita desplegar por error en un clúster remoto.
- **Variables y outputs:** `kubeconfig_path`, `qatu_namespace` (por defecto `qatu`) y `backend_metrics_address` permiten reutilizar el stack. Los outputs indican el namespace, el endpoint OTLP interno, la ruta de trazas del navegador, los endpoints internos de cada servicio y el objetivo de métricas del backend.
- **Acceso:** Grafana se abre como Viewer anónimo con acceso a Explore. Ningún servicio se expone con NodePort; se accede mediante `port-forward` a `127.0.0.1`.
- **CI:** el pipeline de infraestructura valida el formato, ejecuta `terraform validate` y `terraform test` con un proveedor simulado, `promtool` y `amtool`. Los jobs `plan/deploy/verify:observability-lab` son manuales y solo se ejecutan en una rama protegida con un runner propio etiquetado `qatu-observability-local`.

La guía paso a paso está en [`infrastructure/terraform/observability/README.md`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9/infrastructure/terraform/observability/README.md).

### Validación en un clúster local

Ejecutamos la aplicación real en un clúster MicroK8s 1.32 aislado (Ubuntu 24.04 desechable en WSL2, Terraform 1.9.8). Desplegamos Qatu con `deploy-local.sh`, aplicamos el stack con Terraform (28 recursos) y habilitamos el overlay con `--observability`.

| Verificación | Resultado observado |
| --- | --- |
| Pipelines de la rama | Correctos: [frontend 3159103314](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/pipelines/3159103314) (35 pruebas), [backend 3159103343](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/pipelines/3159103343) (25 pruebas) e [infraestructura 3160882746](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/pipelines/3160882746). |
| [`scripts/verify.sh`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/8b7c0ad82c96a1c56ce1e42ef22171b71ae6fdb9/infrastructure/terraform/observability/scripts/verify.sh) | Terminó con código 0: ocho despliegues listos, scrape de Qatu activo, dashboard provisionado y Loki, Tempo y Alertmanager disponibles. |
| Solicitud desde el navegador | Una búsqueda de productos generó `GET /api/products/search` (200) y `POST /otel/v1/traces` (200). |
| Traza FE→BE | En Tempo, la traza `b88085ac7f6ca3b1ccd325b81bb44159` contiene dos servicios: `qatu-frontend GET` (48,2 ms) y su hijo `qatu-backend GET /api/products/search` (37,8 ms). |
| Correlación con logs | En Loki, el evento `http_request` de esa búsqueda tiene el mismo `trace_id` y una duración de 38,2 ms. |

![Traza frontend-backend en Tempo](uploads/c46409c8c8504632ab60355a967493e7/image.jpg){width=900}

![Evento del backend en Loki con el mismo trace_id](uploads/689bf79733294fb9af5111ea2c2e762d/image.jpg){width=900}

---

## Dashboard de observabilidad de Qatu

Se creo la rama feature/dashboard de `feature/observability-week6` donde se desarrolla el dashboard Qatu | Observability el cual reúne las respuestas para el mismo intervalo. Por defecto muestra los últimos 30 minutos y se actualiza cada 15 segundos.

### Seguimiento de una solicitud por los tres repositorios

| Repositorio revisado | Recorrido y decisión para el dashboard |
| --- | --- |
| Frontend | La aplicación web llama a rutas como `/api/products`. Nginx reenvía la solicitud a Express. El cliente puede propagar `traceparent` cuando se habilita el trazado. Para medir el tráfico que recibió Express usamos el contador del servidor, que también funciona con el trazado desactivado. |
| Backend | En `src/infrastructure/observability/http.js`, el middleware incrementa un contador, registra una duración y escribe un evento JSON al finalizar la respuesta o cerrarse la conexión. Las métricas usan `method`, `route` y `status_code`. La ruta se guarda como plantilla o como `unmatched`. |
| Infraestructura | El overlay habilita el servicio interno `backend-metrics` en el puerto 9464. Prometheus consulta `/metrics` cada 15 segundos bajo el job `qatu-backend`. Alloy descubre pods con `app=backend` en el namespace configurado y envía sus logs a Loki. Grafana ya tiene ambas fuentes provisionadas. |

### Diferenciación de disponibilidad de recolección y tráfico

En config/qatu-dashboard.json configuramos Disponibilidad de /metrics como una consulta instantánea. La expresión up{job="qatu-backend"} vale 1 cuando Prometheus logra recoger las métricas y 0 cuando el intento falla. El panel traduce ambos valores a Correcta y Fallida. Si Grafana muestra «Sin datos», hay que comprobar la fuente y la existencia del job. Una recolección correcta puede coexistir con errores en productos o autenticación. La regla existente QatuBackendMetricsUnavailable requiere un minuto de fallo continuado para dispararse.

**Solicitudes por estado HTTP** transforma el contador acumulado en solicitudes por segundo. Aplicamos rate a cada serie antes de sumar para respetar posibles reinicios del contador. Grafana ajusta $__rate_interval a la escala temporal del gráfico.

**sum by (status_code) (rate(http_requests_total{job="qatu-backend"}[$__rate_interval]))**

Una línea 200 en 2 representa un promedio de dos respuestas HTTP 200 por segundo durante la ventana. Un aumento de 404 invita a revisar rutas o recursos solicitados. La serie aborted indica conexiones cerradas antes de completar la respuesta. El tráfico observado corresponde al listener de la aplicación. Prometheus utiliza un listener independiente para sus consultas de métricas.

### Cálculo de errores y conservacion de la latencia p95

Para **Respuestas con error de servidor (5xx)** dividimos la tasa de respuestas 500–599 por la tasa de todas las respuestas HTTP 100–599 y multiplicamos por 100. Ambas tasas usan la misma ventana y excluyen las desconexiones. Por ejemplo, si cuatro de 200 respuestas completadas son 5xx, el resultado es 2 %.

Para **Respuestas con error de servidor (5xx)** dividimos la tasa de respuestas 500–599 por la tasa de todas las respuestas HTTP 100–599 y multiplicamos por 100. Ambas tasas usan la misma ventana y excluyen las desconexiones. Por ejemplo, si cuatro de 200 respuestas completadas son 5xx, el resultado es 2 %.

```promql
100 * (
  sum(rate(http_requests_total{job="qatu-backend",status_code=~"5[0-9][0-9]"}[$__rate_interval]))
  or (0 * sum(rate(http_requests_total{job="qatu-backend",status_code=~"[1-5][0-9][0-9]"}[$__rate_interval])))
) / (sum(rate(http_requests_total{job="qatu-backend",status_code=~"[1-5][0-9][0-9]"}[$__rate_interval])) > 0)
```

El backend crea las series al observar cada código. Si todavía no existe una serie 5xx, la rama `or` devuelve cero cuando hay respuestas. El filtro `> 0` conserva el valor del denominador solo cuando hay tráfico. Así, una ventana sin respuestas queda sin porcentaje. Conviene leerlo junto al volumen, porque un solo fallo entre dos respuestas ya representa el 50 %.

Conservamos **Latencia p95 del backend** para investigar degradaciones incluso cuando las respuestas siguen siendo exitosas.

```promql
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job="qatu-backend"}[$__rate_interval])))
```

La consulta agrupa los buckets por límite superior (`le`). Un p95 de 0,8 s indica que aproximadamente el 95 % de las solicitudes observadas terminó en ese tiempo o menos. Es una estimación del histograma del backend e incluye desconexiones.

### Paso del gráfico al evento en Loki
**Eventos HTTP del backend** selecciona las líneas de la aplicación, interpreta el JSON y conserva los registros de solicitud válidos. Los mensajes de arranque siguen disponibles en Explore con `{app="backend"}`.

```logql
{app="backend"} | json | __error__="" | event="http_request"
```

Si sube la línea 5xx, selecciona el intervalo del pico y usa en Explore la siguiente variante. Compara `method`, `route` y `status_code` para identificar la operación afectada. `duration_ms` es la duración de esa solicitud en milisegundos. Cuando exista un `trace_id`, se puede buscar en Tempo si la traza fue muestreada y exportada.

```logql
{app="backend"} | json | __error__="" | event="http_request" | status_code=~"5[0-9][0-9]"
```

La selección de origen ocurre **antes del envío a Loki**, en `config/config.alloy.tftpl`. El selector de pods conserva `app=backend`. Los access logs y error logs de Nginx pueden incluir IP de cliente y URL con parámetros. Excluirlos de la ingesta reduce la exposición. El filtro JSON del panel solo determina qué se visualiza.

### Verificacion del dashboard

Desde la carpeta de infraestructure/terraform/observability/scripts se ejecuta bash scripts/verify.sh. El script comprueba el scrape, recupera el dashboard provisionado y envía sus consultas a las API de Prometheus y Loki. Sustituye la macro de Grafana por 1m para la consulta directa. Una consulta válida puede devolver un resultado vacío antes de generar tráfico.

![image](uploads/8ce1297705c641c08040edd0286fba12/image.png){width=900 height=437}

![image](uploads/656f63016811cf8cf8d6054026050809/image.png){width=818 height=515}

| Panel | Qué buscar durante el intervalo de pruebas |
|---|---|
| Disponibilidad | **Correcta** después de que Prometheus recoja `/metrics`. |
| Solicitudes | Tres series. La de `200` debería quedar por encima de `404` y `500`. |
| Errores 5xx | Aproximadamente **20 %** durante el tramo de tráfico estable. |
| Latencia p95 | Una curva con muestras durante la prueba. |
| Eventos HTTP | Líneas de `/ok`, `/missing` y `/error`. Una línea de `/error` con `status_code: 500` confirma que el evento llegó a Grafana a través de Loki. |

## Alertas y notificación

### Regla de alerta

Se definió la regla `QatuBackendMetricsUnavailable` (disponibilidad del servicio) en [`config/alerts.yaml`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/infrastructure/terraform/observability/config/alerts.yaml?ref_type=heads).

| Elemento | Valor |
| --- | --- |
| Condición evaluada | `up{job="qatu-backend"} == 0` |
| Duración | `for: 1m` |
| Severidad | `warning` |
| Evaluación | cada 15 s |

`up` vale 0 cuando Prometheus no logra recoger `/metrics`. Se eligió una señal de disponibilidad porque no depende del tráfico y se puede provocar y revertir de forma controlada, escalando el backend a 0 réplicas.

### Notificación

Prometheus envía la alerta a Alertmanager, que agrupa por `alertname` (`group_wait: 5s`, `group_interval: 30s`) y la reenvía al receptor `local-webhook` con `send_resolved: true`. El receptor es un webhook simulado ([`config/webhook.py`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/blob/main/infrastructure/terraform/observability/config/webhook.py?ref_type=heads)) que escribe en stdout un evento `simulated_notification` con el estado (`firing` o `resolved`) y el número de alertas. Se usó un receptor simulado para no incorporar credenciales al repositorio.

### Pruebas

| Prueba                                                                                                                   | Resultado                                             |
| ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| `promtool test rules` sobre `tests/alerts.test.yaml` (pending a los 45 s, firing al minuto, resuelta al volver `up` a 1) | `SUCCESS`                                             |
| `promtool check rules` y `amtool check-config`, con las versiones del CI (Prometheus v3.15.1, Alertmanager v0.30.1)      | `SUCCESS`                                             |
| Webhook aislado con `curl`                                                                                               | 204 a `firing` y `resolved`; 400 a un estado inválido |
| Jobs de CI `check:observability-rules` y `check:observability-alertmanager`                                              | Automatizados en cada pipeline                        |

### Demostración en el clúster

Se escaló el deployment `backend` a 0 réplicas, se esperó a que la alerta pasara a Firing, se consultó el log del webhook, se volvió a 1 réplica y se consultó de nuevo.

![imagen](uploads/1d9fa0f8df335a18ccb63b94f3556d46/imagen.png){width=900 height=490}

![imagen](uploads/3177dea325f644b2f92a05e5aca53aac/imagen.png){width=900 height=411}

![imagen](uploads/397edf3c12a78e068c7f312e1b3009ff/imagen.png){width=900 height=513}

![screenshot-2026-12-06_20-16-43-ghostty](uploads/4e46d2f45283ab8b5f05705f1abf4495/screenshot-2026-12-06_20-16-43-ghostty.png){width=702 height=141}

Además, al aplicar el overlay de Qatu el backend se reinició y `backend-metrics` aún no tenía pod listo: la alerta se disparó y se resolvió sola, y el webhook registró `firing` y luego `resolved`.

## Ejecución aislada y validación integral

Se repitió la validación en una VM Ubuntu 24.04 desechable (VirtualBox, MicroK8s 1.35.6, Terraform 1.9.8), con su propio clúster y sin usar el runner ni el clúster compartidos.

| Verificación                             | Resultado observado                                                                                                                                                                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Despliegue de Qatu con `deploy-local.sh` | Cuatro pods en `Running`; el backend se reinició tres veces al arrancar porque la base de datos aún no estaba lista (`database_startup_failed`, fase `connect`) y se recuperó solo.                                                       |
| Despliegue del stack                     | Pipeline de laboratorio: [URL_DEL_PIPELINE](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/pipelines/3161590043). Jobs: `plan`, `deploy`, `verify`. 28 recursos y ocho pods en `Running`. |
| Runner                                   | Shell, protegido, etiqueta `qatu-observability-local`, instalado en la VM.                                                                                                                                                                |
| `scripts/verify.sh`                      | Ocho rollouts, scrape activo, dashboard provisionado y Loki, Tempo y Alertmanager disponibles.                                                                                                                                            |
| Métricas y logs                          | Dashboard `Qatu \| Observability` con datos y `{app="backend"}` en Loki.                                                                                                                                                                  |
| Traza FE→BE                              | `POST /otel/v1/traces` exitoso y traza con spans de `qatu-frontend` y `qatu-backend` bajo el mismo trace ID.                                                                                                                              |

![imagen](uploads/09eecb5bca54c2295cf879faa92b6efe/imagen.png){width=900 height=490}

![imagen](uploads/25a19b3f3f46e77e407a2d7eebdb33bd/imagen.png){width=900 height=490}

### Link ramas`main`

- [Frontend, tag `actividad-6-entrega`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/tree/actividad-6-entrega?ref_type=tags) (`0c93de8f`)
- [Backend, tag `actividad-6-entrega`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/tree/actividad-6-entrega?ref_type=tags) (`fad98f98`)
- [Infraestructura, tag `actividad-6-entrega`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/tree/actividad-6-entrega?ref_type=tags) (`52219238`)
