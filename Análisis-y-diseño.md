# 1. Introducción

Este proyecto implementa un Middleware Orientado a Mensajes (MOM) en clúster que permite a múltiples aplicaciones comunicarse de manera asincrónica a través de colas y tópicos. El sistema abstrae a las aplicaciones cliente de la complejidad y detalles internos del middleware, proporcionando una API REST para la interacción con clientes y usando gRPC para la comunicación entre los nodos del clúster.

El MOM implementa funcionalidades clave como la creación y gestión de tópicos y colas, el envío y recepción de mensajes, y mecanismos de tolerancia a fallos a través de particionamiento y replicación de datos entre nodos.

# 2. Análisis de Requerimientos

## Requerimientos Funcionales

### Gestión de usuarios
- Registro y autenticación de usuarios  
- Control de acceso basado en propiedad de recursos

### Gestión de tópicos
- Crear tópicos  
- Borrar tópicos  
- Listar tópicos disponibles

### Gestión de colas
- Crear colas  
- Borrar colas  
- Listar colas disponibles

### Manejo de mensajes
- Enviar mensajes a tópicos  
- Enviar mensajes a colas  
- Recibir mensajes de tópicos  
- Consumir mensajes de colas

### Operación en clúster
- Sincronización de estado entre nodos  
- Replicación de mensajes  
- Particionamiento de datos

## Requerimientos No Funcionales

### Seguridad
- Autenticación mediante tokens JWT  
- Control de acceso basado en propietarios

### Escalabilidad
- Arquitectura en clúster con múltiples nodos  
- Balanceo de carga implícito

### Disponibilidad
- Tolerancia a fallos mediante replicación  
- Operación continua incluso con nodos caídos

### Persistencia
- Almacenamiento persistente de usuarios, tópicos, colas y mensajes  
- Recuperación de estado tras reinicio del sistema

### Interoperabilidad
- API REST para clientes  
- Comunicación gRPC entre nodos

# 3. Diseño del Sistema

El sistema se diseñó siguiendo principios de sistemas distribuidos, con enfoque en la modularidad, escalabilidad y tolerancia a fallos. Las principales decisiones de diseño incluyen:

- **Arquitectura basada en APIs**:  
  - REST para clientes  
  - gRPC para comunicación interna

- **Modelo de datos simplificado**:  
  - Se utilizó **SQLite** para almacenamiento persistente  
  - Esquema simple con tablas para **usuarios**, **tópicos**, **colas** y **mensajes**

- **Patrón de replicación**:  
  - Modelo de **replicación activa**, donde cada nodo puede recibir solicitudes y las replica a los demás nodos del clúster

- **Manejo de estado**:  
  - Cada nodo mantiene su propia copia del estado del sistema  
  - Sincronización periódica con otros nodos

- **Modelo de mensajería**:  
  Se implementaron dos patrones:
  - **Tópicos**: Modelo **publicación/suscripción**, donde los mensajes se envían a todos los suscriptores  
  - **Colas**: Modelo **uno-a-uno**, donde cada mensaje es consumido por un solo receptor

# 4. Arquitectura del Sistema

El sistema sigue una arquitectura distribuida con los siguientes componentes principales:

- **Capa de API REST**:  
  Interfaz para clientes externos que permite la gestión de **usuarios**, **tópicos**, **colas** y **mensajes**.

- **Capa de Servicio gRPC**:  
  Responsable de la **comunicación entre nodos** y la **replicación de datos**.

- **Capa de Persistencia**:  
  Manejo del almacenamiento y recuperación de datos utilizando **SQLite**.

- **Capa de Estado**:  
  Gestión del estado del sistema, incluyendo la **sincronización entre nodos**.

La arquitectura permite que cualquier nodo del clúster pueda recibir solicitudes de clientes, procesarlas localmente y replicar los cambios a los demás nodos, lo que proporciona alta disponibilidad y tolerancia a fallos.

# 5. Componentes del Sistema

## API REST (FastAPI)

La API REST expone los siguientes endpoints principales:

- `/auth/`: Gestión de usuarios y autenticación  
- `/messages/topics/`: CRUD de tópicos  
- `/messages/queues/`: CRUD de colas  
- `/messages/messages/`: Envío y recepción de mensajes

## Servicio gRPC

El servicio gRPC implementa las siguientes funcionalidades:

- `ReplicateMessage`: Replica mensajes de tópicos a otros nodos  
- `CreateTopic` / `DeleteTopic`: Replica operaciones de tópicos  
- `CreateQueue` / `DeleteQueue`: Replica operaciones de colas  
- `ListTopics` / `ListQueues`: Consulta tópicos y colas disponibles

## Repositorios de Datos

- **UserRepository**: Gestión de usuarios  
- **TopicRepository**: Gestión de tópicos y sus mensajes  
- **QueueRepository**: Gestión de colas y sus mensajes

## Servicios de Mensajería

- **StateService**: Gestión del estado del sistema  
- **MessagingService**: Replicación de mensajes y operaciones

# 6. Comunicación gRPC

La comunicación entre nodos del clúster se realiza mediante **gRPC**, lo que proporciona un protocolo eficiente y de alto rendimiento basado en **HTTP/2**.

La implementación de gRPC permite:

- **Comunicación bidireccional**: Los nodos pueden tanto enviar como recibir mensajes  
- **Serialización eficiente**: Mediante **Protocol Buffers**  
- **Control de flujo**: Mediante **HTTP/2**  
- **Gestión de conexiones**: Con reintentos y manejo de errores

# 7. Particionamiento y Replicación

## Replicación

El sistema implementa un modelo de **replicación activa** donde:

- Cada nodo del clúster mantiene una **copia completa del estado** (tópicos, colas, mensajes)  
- Las **operaciones de escritura** se aplican primero en el nodo que recibe la solicitud y luego se replican a los demás  
- Se utiliza un **historial de replicación** para evitar ciclos y duplicados

## Particionamiento

Aunque el sistema actual no implementa **particionamiento explícito de datos**, se diseñó con la capacidad de escalar horizontalmente añadiendo más nodos al clúster.

- Cada nodo puede manejar solicitudes independientemente  
- Esto proporciona un **particionamiento implícito de la carga de trabajo**

# 8. Persistencia de Datos

La persistencia de datos se implementa mediante **SQLite**, con un esquema que incluye las siguientes tablas:

- `users`: Almacena información de usuarios  
- `topics`: Almacena información de tópicos  
- `topic_messages`: Almacena mensajes de tópicos  
- `queues`: Almacena información de colas  
- `queue_messages`: Almacena mensajes de colas

El uso de SQLite proporciona:

- **Persistencia sin servidor**: No requiere un servidor de base de datos separado  
- **Transacciones ACID**: Garantiza consistencia en las operaciones  
- **Simplicidad**: Fácil de implementar y mantener

# 9. Seguridad

El sistema implementa los siguientes mecanismos de seguridad:

## Autenticación

- Registro de usuarios con contraseñas  
- Autenticación mediante **tokens JWT** con expiración  
- Verificación de tokens en cada solicitud protegida

## Autorización

- **Control de acceso** basado en propiedad de recursos  
- Solo el propietario puede eliminar tópicos y colas

# 10. Tolerancia a Fallos

El sistema implementa los siguientes mecanismos para tolerancia a fallos:

- **Replicación de datos**: Cada nodo mantiene una copia completa del estado  
- **Detección de nodos caídos**: Mediante verificación de conexión periódica  
- **Reintentos en comunicación**: Las operaciones de replicación incluyen reintentos con backoff  
- **Transacciones atómicas**: Para operaciones críticas como el consumo de mensajes  
- **Sincronización al inicio**: Los nodos sincronizan su estado al unirse al clúster

# 11. Conclusiones

El Middleware Orientado a Mensajes (MOM) implementado cumple con los requerimientos establecidos, proporcionando un sistema distribuido, escalable y tolerante a fallos para la comunicación asincrónica entre aplicaciones.

## Principales fortalezas del sistema

- **Arquitectura distribuida**: Proporciona alta disponibilidad y escalabilidad.  
- **API REST simple**: Facilita la integración con clientes.  
- **Comunicación gRPC eficiente**: Optimiza la comunicación entre nodos.  
- **Persistencia de datos**: Garantiza la durabilidad de la información.  
- **Mecanismos de seguridad**: Protege los datos y controla el acceso.

## Mejoras futuras

- **Implementación de particionamiento explícito**: Para mejorar la escalabilidad.  
- **Integración con sistemas de monitoreo**: Para facilitar la operación.  
- **Cifrado de mensajes**: Para aumentar la seguridad.  
- **Mejoras en el algoritmo de replicación**: Para optimizar el rendimiento.  
- **Soporte para transacciones distribuidas**: Para operaciones atómicas entre nodos.
