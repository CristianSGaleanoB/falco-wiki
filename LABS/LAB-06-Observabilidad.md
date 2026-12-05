# Laboratorio 6: observabilidad de Qatu

## Objetivo y estado

Preparar una solución reproducible de observabilidad para Qatu en MicroK8s que permita consultar métricas, registros, trazas y alertas. Este documento es un borrador local de coordinación: todavía no acredita un despliegue ni un pipeline ejecutado para la semana 6.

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

## Avance de Cristian: implementación local

En las ramas locales `feature/observability-week6` se prepararon instrumentación de frontend y backend, métricas internas, configuración Terraform del stack, dashboard y alerta con receptor simulado. Se prepararon pruebas para los componentes; las ejecuciones locales reportaron 35 pruebas aprobadas en frontend y 13 en backend, además de validaciones simuladas de Terraform.

Los cambios de semana 6 aún no tienen commits ni se han publicado. La revisión independiente quedó incompleta; no se ha verificado el despliegue real, la traza completa ni la entrega de una notificación en MicroK8s. Las referencias de la sección anterior son commits base de semana 5, no commits de estos cambios.

## Arquitectura prevista

El frontend propaga el contexto de la solicitud al backend; un colector recibe las trazas y las envía al sistema de consulta. Prometheus recopila métricas, Alloy recopila logs y Grafana permite visualizar las señales. Las métricas de aplicación se habilitan en un servicio interno separado; el trazado del navegador es optativo. Esta descripción corresponde al diseño implementado localmente y requiere validación integral en un clúster.

## Evidencias y decisiones pendientes

- Verificar la configuración del runner y utilizar un estado Terraform aislado para el entorno local.
- Comprobar una traza real con frontend y backend, paneles de métricas y logs, y una alerta con notificación real o simulada.
- Registrar los commits de semana 6 cuando existan y añadir los enlaces de los pipelines y las capturas reales.
- Integrar los cambios mediante el flujo acordado por el equipo; la rúbrica exige referencias que formen parte de `main`.
