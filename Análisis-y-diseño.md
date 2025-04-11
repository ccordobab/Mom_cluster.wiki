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
