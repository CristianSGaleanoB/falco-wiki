# Diseño Inicial de Seguridad de QATU

Este diseño es conceptual y sirve como base para futuras decisiones de implementación.
## 1. Hardening

Se proponen las siguientes medidas para reducir la superficie de ataque del entorno:

| Medida                                        | Justificación                                                                                                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Actualización de sistemas y dependencias**  | Mantener los sistemas operativos, servicios y dependencias actualizados permite corregir vulnerabilidades conocidas.                              |
| **Principio de mínimo privilegio**            | Cada usuario y servicio tendrá únicamente los permisos necesarios para realizar sus tareas, reduciendo el impacto de una cuenta comprometida.     |
| **Deshabilitación de servicios innecesarios** | Reducir los servicios y puertos expuestos disminuye los posibles puntos de entrada para un atacante.                                              |
| **Gestión segura de credenciales**            | Evitar contraseñas, tokens y claves almacenados en el código fuente, utilizando mecanismos seguros de configuración y almacenamiento de secretos. |
| **Registro y monitoreo de eventos**           | Registrar accesos, errores y actividades sospechosas permite detectar incidentes y facilitar su investigación.                                    |

## 2. Modelo Zero Trust

El modelo Zero Trust se basa en no confiar automáticamente en ningún usuario, dispositivo o componente, incluso si se encuentra dentro de la infraestructura del sistema. Cada acceso debe verificarse y autorizarse según la identidad, los permisos y el contexto de la solicitud.

En QATU se propone aplicar los siguientes principios:

- **Verificación de identidad:** autenticar a los usuarios antes de permitir el acceso a las funcionalidades protegidas.
- **Autorización por roles y permisos:** distinguir los permisos de clientes y administradores, limitando las operaciones que cada uno puede realizar.
- **Validación de cada solicitud:** comprobar la autorización en cada operación protegida, sin asumir que una sesión autenticada tiene acceso a todos los recursos.
- **Acceso mínimo entre componentes:** permitir que cada servicio se comunique únicamente con los componentes que necesita.
- **Monitoreo continuo:** registrar y revisar los accesos para identificar comportamientos anómalos.

La aplicación de Zero Trust no implica únicamente autenticar a los usuarios. También tenemos que tener en cuenta controlar las comunicaciones internas y los permisos de los servicios.

## 3. Microsegmentación

Se propone dividir lógicamente la infraestructura de QATU en segmentos según la función de cada componente. La comunicación entre segmentos estará restringida por reglas explícitas, siguiendo el principio de denegar por defecto y permitir únicamente los flujos necesarios.

|Segmento|Componentes o recursos|Acceso permitido|
|---|---|---|
|**Zona de entrada**|Punto de entrada web o proxy inverso, si existe|Recibir tráfico externo y derivarlo hacia los servicios autorizados.|
|**Zona de aplicación**|Backend y lógica de negocio|Recibir solicitudes desde la zona de entrada y comunicarse con los recursos internos necesarios.|
|**Zona de datos**|Base de datos y almacenamiento persistente|Aceptar conexiones únicamente desde los componentes autorizados.|
|**Zona administrativa**|Herramientas de administración y acceso de operadores|Permitir el acceso únicamente a personas autorizadas, mediante mecanismos de administración seguros.|
|**Zona de monitoreo**|Registros, métricas y herramientas de observabilidad|Recibir los datos de monitoreo de los componentes autorizados y restringir el acceso a sus interfaces.|

Estas zonas son una propuesta lógica. Su implementación concreta dependerá de la arquitectura y de las herramientas utilizadas por el proyecto.

### Reglas de comunicación

Las siguientes reglas definen el comportamiento esperado entre los segmentos:

1. El tráfico externo solo podrá ingresar por los puntos de entrada autorizados
2. El backend podrá acceder a la base de datos únicamente mediante las conexiones necesarias
3. La base de datos no deberá exponerse directamente a Internet ni aceptar conexiones arbitrarias desde otros segmentos
4. Las herramientas administrativas solo serán accesibles por operadores autorizados y desde los medios de acceso definidos
5. Los servicios podrán enviar registros y métricas al sistema de monitoreo, pero este no tendrá acceso general a los recursos de la aplicación
6. Todo flujo no definido explícitamente estará bloqueado por defecto

### Esquema lógico

```plantuml

@startuml
title QATU - Microsegmentación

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

Usuario --> [Proxy]
[Proxy] --> [Backend]
[Backend] --> DB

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