# Laboratorio 4: despliegue de Qatu en MicroK8s

## Objetivo y estado

Desplegar el frontend y el backend de Qatu en una máquina virtual local con MicroK8s, a partir de la configuración de contenedores existente. En la prueba realizada, los cuatro pods quedaron en ejecución, el backend respondió por HTTP y el frontend abrió en un navegador. Los manifiestos se integraron en `main` mediante la [Merge Request !4](https://gitlab.com/jala-university1/cohort-3/ES.CSSA-366.GA.T2.26.M3/SB/falco/infrastructure/-/merge_requests/4), con el commit de integración `9cfe56a5e77bd51885961993295529f1491f7f3f`.

## Contenerización y orquestación

- VM local `qatu-microk8s-lab`, Ubuntu 24.04 LTS y MicroK8s con Kubernetes `v1.35.6`.
- Docker `29.1.3` para construir las imágenes y Kompose `1.38.0` para examinar la conversión desde Compose.
- Código del frontend: `e5279284a3d4de22ca082294bba77cd69630952c`. Código del backend: `291190454ef73229d5cc40a87073f9e46480a27f`.

Kompose generó manifiestos de prueba desde `docker-compose.yml` usando valores ficticios. La conversión mostró que no se generó el Service de PostgreSQL y que las rutas de los archivos SQL del host no se podían trasladar directamente. Los manifiestos se adaptaron antes del despliegue; no se presenta el archivo final como una conversión automática sin cambios.

## Arquitectura del sistema

El despliegue observado usa el namespace `qatu` y un pod para cada componente: frontend, backend, PostgreSQL y Mosquitto. Los Services exponen el frontend y el backend mediante NodePort, mientras que la base de datos y el broker quedan con ClusterIP. El proxy NGINX del frontend dirige las rutas de la API al backend.

Se utilizaron dos solicitudes de almacenamiento persistente (PVC): `postgres-data` para PostgreSQL y `backend-uploads` para los archivos del backend. `hostpath-storage` asigna espacio en el disco de la VM; es una solución para este laboratorio de un nodo y no reemplaza una copia de seguridad.

## Decisiones técnicas

La base de datos utiliza los archivos SQL versionados del backend para inicializar un volumen vacío. El script genera una contraseña para una instalación nueva, conserva los Secrets existentes y se detiene si el PVC de PostgreSQL existe pero falta el Secret con su contraseña. La configuración web de Firebase se usa al construir el frontend; el archivo de la cuenta de servicio se proporciona por separado y no se incluye en Git.

## Validación observada

| Comprobación | Resultado observado |
| --- | --- |
| `microk8s kubectl get pods,svc,pvc -n qatu` | Cuatro pods en `1/1 Running`, servicios visibles y ambos PVC en `Bound`. El backend mostraba dos reinicios anteriores. |
| `curl -i --max-time 10 http://127.0.0.1:30300/` en la VM | `HTTP/1.1 200 OK` y respuesta JSON que identifica `QATU API`. |
| `curl -I --max-time 10 http://127.0.0.1:30080/` en la VM | `HTTP/1.1 200 OK` del frontend. |
| Navegador en Windows mediante túnel SSH | Se visualizó la página principal de Qatu en `http://127.0.0.1:18080/`. |

El primer intento de despliegue agotó el tiempo de espera. Después de reiniciar la VM y esperar el arranque de los componentes de MicroK8s, los recursos anteriores pasaron a estado listo sin volver a ejecutar el script. Las capturas de estas comprobaciones forman parte del informe individual del laboratorio.

## Limitaciones y pendientes

- La carga de la página y la respuesta de la API no prueban el inicio de sesión, todas las funcionalidades ni la estabilidad a largo plazo.
- El broker MQTT admite conexiones anónimas dentro del clúster; no se validó la mensajería en tiempo real. Esta configuración no es adecuada para producción.
- Los Secrets de Kubernetes no se cifran por el solo hecho de estar codificados en base64. El cifrado del almacén de MicroK8s y del archivo local de credenciales no se ha comprobado ni configurado en esta práctica.
- El acceso del navegador se realizó mediante túnel SSH, no mediante acceso directo a la IP de la VM. Tampoco se validaron Ingress, alta disponibilidad ni escalado automático para Qatu.

## Referencias

- Material del curso: `Reference/02-AdministracióndeSistemasOn-Premises.pdf`.
- [Instalación de Kompose](https://kompose.io/installation/).
- [Objetos de Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/).
- [Buenas prácticas para Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/).
