---
title: 'Lab 01: Diseño Inicial de Infraestructura y Seguridad'
---
**Curso:** Administración de Sistemas\
**Semana:** 1

**Equipo:**

* Zaid Pantoja
* Victor Realpe
* Facundo Villoldo
* Cristian Galeano

## 1. Descripción del laboratorio

### Objetivo

Establecer las bases organizativas, técnicas y de seguridad del Capstone Project, reutilizando la aplicación Qatu Marketplace desarrollada en cursos anteriores.

### Resumen ejecutivo

## 2. Organización del equipo

| Responsable | Actividades asignadas |
|-------------|-----------------------|
| **Cristian Galeano** | Configuración Kanban, migración de repositorios e Integración Continua (CI). |
| **Victor Realpe, Zaid Pantoja** | Documentación general del proyecto, alcance, reutilización del proyecto base y arquitectura del sistema. |
| **Victor Realpe, Zaid Pantoja** | Modelos Cloud, responsabilidad compartida, organización del proyecto, CI/CD y decisiones técnicas. |
| **Facundo Villoldo** | Diseño inicial de seguridad (Hardening, Zero Trust y Microsegmentación) y elaboración del PDF final. |

### Tablero Kanban

**Enlace:** https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/boards#/

El proyecto utiliza GitLab Issue Board para organizar y supervisar las actividades mediante cuatro columnas:

* Todo
* In Progress
* Review
* Done

## 3. Repositorios del proyecto

| Componente | Repositorio | Proyecto original |
|------------|-------------|-------------------|
| Frontend | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend | qatu-frontend |
| Backend | [https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/backend](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure) | qatu-backend |
| Infraestructura | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/frontend | qatu-service |

## 4. Actividades y evidencias

Las actividades, sus criterios de aceptación y las evidencias de ejecución se gestionan directamente en sus respectivas Issues de GitLab.

| Issue | Actividad | Responsable | Evidencia |
|-------|-----------|-------------|-----------|
| US-01 | Configuración Kanban | Cristian Galeano | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/1 |
| US-02 | Migración del proyecto Qatu | Cristian Galeano | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/2 |
| US-03 | Integración Continua | Cristian Galeano | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/3 |
| US-04 | Proyecto y arquitectura | Victor Realpe / Zaid Pantoja | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/4 |
| US-05 | Cloud y organización | Victor Realpe / Zaid Pantoja | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/5 |
| US-06 | Diseño inicial de seguridad | Facundo Villoldo | https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/work_items/6 |
| US-07 | Entrega final PDF | Facundo Villoldo | \[Issue\] |

## 5. Documentación técnica

| Sección | Referencia |
|---------|------------|
| Descripción General del Proyecto | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Project-Overview] |
| Alcance | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Scope] |
| Reutilización del Proyecto Base | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Base-Project-Reuse] |
| Arquitectura del Sistema | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/System-Architecture] |
| Modelo Cloud y Responsabilidad Compartida | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Cloud-Model-and-Shared-Responsibility] |
| Organización del Proyecto y Flujo de Trabajo | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Project-Organization-and-Workflow] |
| Integración Continua y Entrega | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Continuous-Integration-and-Delivery] |
| Seguridad | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/security] |
| Decisiones Técnicas | \[https://gitlab.com/groups/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/-/wikis/home/Technical-Decisions] |

## 6. Resultados y conclusiones

En este laboratorio establecimos las bases técnicas y de oraganización del Capstone Project a partir de la aplicación Qatu Marketplace que desarrollamos en un  curso anterior. Configuramos un tablero Kanban para gestionar las tareas, organizamos los repositorios por componentes y definimos una estructura inicial de trabajo basada en GitLab, integración continua y documentación en la Wiki del proyecto.

Además, elaboramos el diseño inicial de seguridad, contemplando medidas de hardening, el modelo Zero Trust y la microsegmentación lógica. Como próximos pasos, buscaremos consolidar estas configuraciones, validar los pipelines de CI y continuar ampliando la documentación a medida que avance el curso. Esta primera etapa nos permitió distribuir responsabilidades y establecer una base de trabajo para el desarrollo del proyecto.

## 7. Entrega final

**Documento PDF:** \[Referencia al archivo\]\
**Plataforma de entrega:** Canvas\
**Laboratorio:** Actividad #1, Semana 1