# Laboratorio 6: observabilidad de Qatu

## Objetivo y estado

Preparar una solución reproducible de observabilidad para Qatu en MicroK8s que permita consultar métricas, registros, trazas y alertas. Esta página organiza la colaboración; todavía no acredita un despliegue ni un pipeline ejecutado para la semana 6.

## Reparto de trabajo

| Persona | Responsabilidad técnica | Entregable |
| --- | --- | --- |
| 1. Cristian | Instrumentación de frontend y backend y base Terraform del stack. | Código, configuración reproducible, pruebas y guía de ejecución. |
| 2. Victor R | Dashboards y consultas de métricas y logs. | Paneles versionados, consultas y explicación de interpretación con datos de prueba. |
| 3. Facundo V | Alertas, notificación y automatización de pruebas. | Regla, receptor real o simulado y pruebas de activación y recuperación. |
| 4 | Ejecución aislada y validación integral. | Resultados del despliegue y capturas de métricas, logs, traza completa y notificación. |

Cada persona documentará su contribución en la Wiki; el equipo integrará las evidencias y el PDF. Las personas 2 y 3 pueden trabajar con contratos y datos de prueba en paralelo, y la persona 4 puede preparar el entorno en paralelo. La ejecución integral requiere una versión ejecutable integrada.

## Base de la semana 5

La implementación parte de las siguientes referencias de `main`:

- [Frontend: `dddb6f482c9b154a86573b767b0911ac52e2fede`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/commit/dddb6f482c9b154a86573b767b0911ac52e2fede).
- [Backend: `c5d624d66103084941fac053b89def71451ba390`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/commit/c5d624d66103084941fac053b89def71451ba390).
- [Infraestructura: `78197e17b1f742e67922500d214f905321d35e2f`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/commit/78197e17b1f742e67922500d214f905321d35e2f).

## Avance de Cristian: implementación preparada

En las ramas `feature/observability-week6` se prepararon instrumentación de frontend y backend, métricas internas, configuración Terraform del stack, dashboard y alerta con receptor simulado. Las ejecuciones locales reportaron 35 pruebas aprobadas en frontend y 25 en backend, además de validaciones simuladas de Terraform.

Los cambios de semana 6 están publicados en la rama `feature/observability-week6` de cada repositorio:

- [Frontend: `f76aafa37e6bc5becc27d09c54fe19b8c803fee1`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend/-/commit/f76aafa37e6bc5becc27d09c54fe19b8c803fee1).
- [Backend: `cd852983e00032983f342c5c214019fe949f4896`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/commit/cd852983e00032983f342c5c214019fe949f4896) y [corrección `e94f780c6b0adfb54e7a7c6cd70765934201d088`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend/-/commit/e94f780c6b0adfb54e7a7c6cd70765934201d088).
- [Infraestructura: `3162e1ef63e08c72b6c88c86e281e98678b3f0f5`](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/commit/3162e1ef63e08c72b6c88c86e281e98678b3f0f5).

La revisión independiente verificó las correcciones de privacidad en la configuración; aún no se ha verificado el despliegue real, la traza completa ni la entrega de una notificación en MicroK8s. Estos commits todavía no forman parte de `main`.

## Pasos para la siguiente persona

1. Obtener las ramas `feature/observability-week6` de los tres repositorios y confirmar que contienen los commits indicados arriba. Trabajar en una rama propia; no modificar directamente `main`.
2. Persona 2: revisar el dashboard y las consultas de Prometheus y Loki en `infrastructure/terraform/observability/config/`. Preparar paneles y explicar cómo interpretar disponibilidad, solicitudes, errores y logs. La configuración actual recoge logs del backend, no de Nginx, para reducir la exposición de datos.
3. Persona 3: revisar `config/alerts.yaml`, `config/alertmanager.yaml` y `config/webhook.py`; preparar una prueba de activación, recuperación y notificación simulada, sin incorporar credenciales al repositorio.
4. Persona 4: preparar una VM Linux desechable con MicroK8s, acceso local y un runner aislado. Seguir `infrastructure/terraform/observability/README.md`; no utilizar el runner compartido ni un clúster remoto. Desplegar solo tras integrar las versiones del equipo y capturar métricas, logs, una traza FE→BE y la notificación.
5. Cada integrante registra su contribución y sus evidencias en esta Wiki. Integrar mediante los MR acordados y validar los pipelines; la entrega exige commits o tags en `main` y evidencias reales.

## Arquitectura prevista

El frontend propaga el contexto de la solicitud al backend; un colector recibe las trazas y las envía al sistema de consulta. Prometheus recopila métricas, Alloy recopila logs y Grafana permite visualizar las señales. Las métricas de aplicación se habilitan en un servicio interno separado; el trazado del navegador es optativo. Esta descripción corresponde al diseño implementado localmente y requiere validación integral en un clúster.

## Evidencias y decisiones pendientes

- Verificar la configuración del runner y utilizar un estado Terraform aislado para el entorno local.
- Comprobar una traza real con frontend y backend, paneles de métricas y logs, y una alerta con notificación real o simulada.
- Añadir los enlaces de los pipelines y las capturas reales.
- Evaluar las observaciones posteriores a la revisión del backend: cierre durante el arranque, nuevas solicitudes en conexiones activas durante el drenaje, claridad del diagnóstico de apagado y prueba con una solicitud que finaliza dentro del plazo.
- Integrar los cambios mediante el flujo acordado por el equipo; la rúbrica exige referencias que formen parte de `main`.
