## 1. Hardening

El hardening consiste en reducir las vulnerabilidades de los sistemas mediante configuraciones seguras, eliminación de componentes innecesarios y control de accesos.

Las siguientes medidas se proponen para los componentes de Qatu:

|Medida|Componente|Justificación|
|---|---|---|
|Mantener actualizados los componentes y sus dependencias.|Frontend, backend e infraestructura|Reduce la exposición a vulnerabilidades conocidas en las aplicaciones, bibliotecas y servicios utilizados.|
|Aplicar el principio de mínimo privilegio.|Backend, base de datos e infraestructura|Limita los permisos de usuarios y servicios, reduciendo el impacto de una cuenta comprometida.|
|Deshabilitar servicios y puertos innecesarios.|Infraestructura|Reduce los puntos de entrada disponibles para posibles ataques.|
|Gestionar las credenciales de forma segura.|Backend, base de datos e infraestructura|Evita exponer contraseñas, claves y tokens en el código fuente o en los repositorios.|
|Registrar eventos relevantes y supervisar los accesos.|Backend e infraestructura|Facilita la detección de actividades sospechosas y el análisis de incidentes.|

## 2. Modelo Zero Trust

Zero Trust es un modelo de seguridad basado en no confiar automáticamente en ningún usuario, dispositivo o componente, aunque se encuentre dentro de la red interna.

En Qatu Marketplace se propone aplicar los siguientes principios:

- Verificación de identidad: comprobar la identidad de los usuarios antes de permitir el acceso a las funciones protegidas.
- Autorización explícita: validar que cada usuario tenga permiso para realizar la acción solicitada.
- Validación de solicitudes: comprobar los permisos en cada operación protegida, sin asumir que una solicitud es confiable por provenir de una sesión previamente autenticada.
- Mínimo privilegio: otorgar únicamente los permisos necesarios a cada usuario y componente.
- Protección de las comunicaciones: utilizar HTTPS para las comunicaciones externas y proteger las comunicaciones internas cuando corresponda.
- Monitoreo: registrar eventos relevantes para identificar posibles accesos indebidos.

### Autenticación, autorización y mínimo privilegio

**Autenticación:** permite verificar quién es el usuario. Por ejemplo, Qatu deberá comprobar las credenciales al iniciar sesión antes de permitir el acceso a funciones protegidas

**Autorización:** determina qué acciones puede realizar un usuario autenticado. Por ejemplo, un cliente podrá gestionar sus propias operaciones, mientras que un administrador podrá acceder a las funciones administrativas que tenga asignadas

**Mínimo privilegio:** limita los permisos a lo estrictamente necesario. Por ejemplo, el frontend no deberá conectarse directamente a la base de datos; las operaciones sobre los datos se realizarán a través del backend, con permisos controlados

## 3. Microsegmentación

### Esquema lógico

El siguiente diagrama representa una propuesta conceptual de segmentación para Qatu Marketplace.

```
@startuml
title Qatu Marketplace - Microsegmentación

actor Usuario

package "Zona de entrada" {
    [Proxy]
}

package "Zona de aplicación" {
    [Backend]
}

package "Zona de datos" {
    database "Base de datos" as DB
}

package "Zona administrativa" {
    [Administración]
}

package "Zona de monitoreo" {
    [Monitoreo]
}

Usuario --> [Proxy] : HTTPS
[Proxy] --> [Backend] : Solicitudes autorizadas
[Backend] --> DB : Consultas necesarias

[Administración] --> [Backend] : Acceso autorizado

[Proxy] ..> [Monitoreo] : Logs
[Backend] ..> [Monitoreo] : Logs
DB ..> [Monitoreo] : Eventos

note bottom of DB
  Sin acceso directo
  desde Internet
end note

note bottom
  Denegar por defecto.
  Permitir solo comunicaciones necesarias.
end note

@enduml
```

**Descripción de las zonas:**

- **Zona de entrada:** recibe las solicitudes externas mediante un punto de entrada controlado, representado por el proxy
- **Zona de aplicación:** contiene el backend, responsable de procesar las solicitudes y aplicar las reglas de negocio
- **Zona de datos:** contiene la base de datos y restringe el acceso a los componentes autorizados
- **Zona administrativa:** agrupa los accesos destinados a tareas de administración, limitados al personal autorizado
- **Zona de monitoreo:** recibe logs y eventos para facilitar la supervisión del sistema

El proxy y las zonas representadas son elementos propuestos para el diseño lógico. Su implementación concreta dependerá de la arquitectura definitiva de Qatu.
### Comunicaciones permitidas y restringidas

La política general será denegar por defecto y permitir únicamente las comunicaciones necesarias.

| Origen                     | Destino                    | Política                                  | Justificación                                                |
| -------------------------- | -------------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| Usuario externo            | Proxy                      | Permitida mediante HTTPS                  | Permite el acceso controlado a la aplicación.                |
| Proxy                      | Backend                    | Permitida                                 | Permite procesar las solicitudes recibidas.                  |
| Backend                    | Base de datos              | Permitida con permisos limitados          | Permite las operaciones necesarias sobre los datos           |
| Administración             | Backend                    | Permitida a personal autorizado           | Permite realizar tareas administrativas controladas          |
| Proxy                      | Monitoreo                  | Permitida para enviar logs                | Facilita la supervisión del punto de entrada                 |
| Backend                    | Monitoreo                  | Permitida para enviar logs                | Facilita el análisis de errores y eventos                    |
| Base de datos              | Monitoreo                  | Permitida para enviar eventos compatibles | Facilita la detección de comportamientos anómalos            |
| Internet                   | Base de datos              | Restringida                               | Evita la exposición directa de los datos                     |
| Frontend                   | Base de datos              | Restringida                               | Obliga a acceder a los datos a través del backend            |
| Componentes no autorizados | Otros componentes internos | Restringida                               | Reduce el riesgo de movimientos laterales dentro del sistema |

Vamos a definir los puertos y protocolos específicos cuando se determine la infraestructura definitiva.