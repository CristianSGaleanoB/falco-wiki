# Laboratorio 8: demostración final con compras, autoescalado y observabilidad

## Objetivo y estado

Demostrar Qatu de punta a punta: compras reales bajo una carga alta, autoescalado de frontend y backend, y métricas, registros, trazas y alertas visibles durante la prueba.

**Estado:** implementado y validado el 11 de diciembre de 2026 en un clúster local. Las dos ramas se integraron en `main` el 15 de diciembre de 2026. El pipeline del backend terminó en verde, incluida la publicación de la imagen. En el de infraestructura pasaron las nueve revisiones; `plan`, `deploy` y `verify` siguen pendientes porque el runner `microk8s-wsl` está apagado.

| Repositorio | Rama | Commits | Integración en `main` |
| --- | --- | --- | --- |
| Backend | `feature/purchases` | `7868a71`, `6ad0bca` | MR !5, `9fb1b11` |
| Infraestructura | `feature/final-demo-load-test` | `9bcce43`, `f7b67d2`, `d3cce4e`, `2aa05c7` | MR !15, `7d14d24` |

## Qué se hizo y por qué

- **Compra real:** `POST /api/purchases` exige un token de Firebase y descuenta el stock con un único `UPDATE` condicional, en la misma transacción que guarda la compra. Así, varios pods pueden vender el mismo producto sin superar el stock.
- **Prueba de carga:** k6 combina 60 visitantes, 30 compradores y 50 usuarios que compiten por una oferta de 200 unidades. Al terminar, un script compara las compras y el stock en PostgreSQL.
- **Observabilidad desde Terraform:** la variable `observability` de la raíz principal activa las métricas y trazas. Está desactivada por defecto y, en ese caso, la configuración de nginx no cambia.
- **Métricas por pod:** un Service sin IP propia permite que Prometheus descubra cada pod que crea el HPA.
- **Alerta por ausencia:** la regla también se activa cuando no queda ningún pod del backend.
- **Límites de memoria:** Grafana, Alloy y el Collector releían sus binarios sin parar porque su límite era demasiado bajo. Al subirlo, el disco dejó de estar saturado.

## Resultados

| Medida | Valor |
| --- | --- |
| Peticiones | 246.622 (512 por segundo), 0 fallidas |
| Compras | 11.767 (24,4 por segundo) |
| Latencia p95 | 525 ms; 1,67 s en las compras |
| Backend | De 1 a 5 pods; primer escalado a los 52 s |
| Frontend | De 1 a 4 pods; primer escalado a los 62 s |
| Vuelta al mínimo | 143 s después de la carga |
| Oferta | 200 de 200 unidades; 3.953 intentos rechazados con `409` |

![Pods del backend y compras por segundo](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/grafana-escalado.png)

![Dashboard al terminar la prueba](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/grafana-despues.png)

![Pods y HPA durante la carga](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/hpa-pico.png)

![Auditoría de datos y tasas](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/prueba-compras.png)

Con los cinco pods activos, la CPU del backend siguió cerca del 800 % de lo solicitado. Atender más carga exige subir el máximo de réplicas o la CPU solicitada, y revisar PostgreSQL, que sigue en una réplica.

## Observabilidad

![Prometheus recoge los cinco pods](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/prometheus-targets.png)

![Compras en Loki](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/logs-compras.png)

![Traza del navegador al backend en Tempo](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/traza-tempo.png)

Para probar la alerta redujimos el backend a 0 réplicas a las 15:05:17 UTC. Se activó a las 15:06:38, se notificó a las 15:06:53 y se recuperó a las 15:08:23. El receptor es un webhook simulado.

![Alerta en Alertmanager](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/alertmanager-alerta.png)

![Notificaciones](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/notificaciones-alerta.png)

## Seguridad

![Comprobaciones de seguridad](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/seguridad.png)

## Cómo repetirlo

Con Docker y Bash, desde el repositorio de infraestructura:

```bash
BACKEND_IMAGE_TAG=... FRONTEND_IMAGE_TAG=... FIREBASE_ADMIN_JSON=... bash infrastructure/local/qatu-local.sh up
bash infrastructure/local/qatu-local.sh observability
FIREBASE_WEB_API_KEY=... bash infrastructure/local/qatu-local.sh checkout-test
bash infrastructure/local/qatu-local.sh down
```

`up` recreó el clúster en 279 segundos con las imágenes ya descargadas:

![Verificación del despliegue](uploads/8c2e5d1f7a934b60b1d4e8f3a6c97052/despliegue-up.png)

## Pendiente

- Encender el runner `microk8s-wsl` para completar `plan`, `deploy` y `verify` en el pipeline de infraestructura.
- Añadir el botón de compra en el frontend.
- HTTPS, NetworkPolicies, imágenes de la aplicación sin usuario root, análisis de vulnerabilidades e inicio de sesión en Grafana.
- Conectar la alerta a un canal real.
