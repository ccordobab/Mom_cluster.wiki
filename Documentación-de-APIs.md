# 1. Introducción
Este documento describe las APIs proporcionadas por el Middleware Orientado a Mensajes (MOM), tanto la API REST para comunicación Cliente-MOM como la API gRPC para comunicación MOM-MOM.

# 2. API REST (Cliente-MOM)
La API REST permite a los clientes interactuar con el sistema MOM, gestionando usuarios, tópicos, colas y mensajes. Todas las rutas API tienen el prefijo base /messages.

## 2.1 Autenticación
### Registro de Usuario
* Endpoint: POST /auth/register
* Descripción: Registra un nuevo usuario en el sistema
* Cuerpo de la Solicitud: 
{ "username": "string",  "password": "string" }  
* Respuesta Exitosa (200):
 {  "message": "Usuario registrado"}
* Respuesta de Error (400):
 {  "detail": "El usuario ya existe"}

### Inicio de Sesión
* Endpoint: POST /auth/login
* Descripción: Autentica un usuario y devuelve un token JWT
* Cuerpo de la Solicitud:
 {  "username": "string",  "password": "string"}
* Respuesta Exitosa (200):
 {  "token": "string"}
* Respuesta de Error (401):
 {  "detail": "Usuario no encontrado"}
o
 {  "detail": "Contraseña incorrecta"}

### Listar Usuarios
* Endpoint: GET /auth/users
* Descripción: Devuelve la lista de todos los usuarios registrados
* Respuesta Exitosa (200):
 {  "users": ["user1", "user2", "..."]}

## 2.2 Gestión de Tópicos
### Crear Tópico
* Endpoint: POST /messages/topics
* Descripción: Crea un nuevo tópico
* Parámetros de Query:
  * token: Token JWT de autenticación
* Cuerpo de la Solicitud:
 {  "name": "string",  "owner": "string"}
* Respuesta Exitosa (200):
 {  "message": "Tópico {name} creado"}
* Respuesta de Error (400):
 {  "detail": "Tópico ya existe"}

### Eliminar Tópico
* Endpoint: DELETE /messages/topics/{topic_name}
* Descripción: Elimina un tópico existente
* Parámetros de Path:
  * topic_name: Nombre del tópico a eliminar
* Parámetros de Query:
  * token: Token JWT de autenticación
* Respuesta Exitosa (200):
 {  "message": "Tópico {topic_name} eliminado"}
* Respuesta de Error (404):
 {  "detail": "Tópico no encontrado"}
* Respuesta de Error (403):
 {  "detail": "No autorizado para eliminar este tópico"}

### Listar Tópicos
* Endpoint: GET /messages/topics
* Descripción: Lista todos los tópicos disponibles
* Respuesta Exitosa (200):
 {  "topics": ["topico1", "topico2", "..."]}

## 2.3 Gestión de Colas
### Crear Cola
* Endpoint: POST /messages/queues
* Descripción: Crea una nueva cola
* Parámetros de Query:
  * token: Token JWT de autenticación
* Cuerpo de la Solicitud:
 {  "name": "string",  "owner": "string"}
* Respuesta Exitosa (200):
 {  "message": "Cola {name} creada"}
* Respuesta de Error (400):
 {  "detail": "Cola ya existe"}

### Eliminar Cola
* Endpoint: DELETE /messages/queues/{queue_name}
* Descripción: Elimina una cola existente
* Parámetros de Path:
  * queue_name: Nombre de la cola a eliminar
* Parámetros de Query:
  * token: Token JWT de autenticación
* Respuesta Exitosa (200):
 {  "message": "Cola {queue_name} eliminada"}
* Respuesta de Error (404):
 {  "detail": "Cola no encontrada"}
* Respuesta de Error (403):
 {  "detail": "No autorizado para eliminar esta cola"}

### Listar Colas
* Endpoint: GET /messages/queues
* Descripción: Lista todas las colas disponibles
* Respuesta Exitosa (200):
 {  "queues": ["cola1", "cola2", "..."]}

## 2.4 Mensajería
### Enviar Mensaje a Tópico
* Endpoint: POST /messages/messages/topic/{topic_name}
* Descripción: Envía un mensaje a un tópico específico
* Parámetros de Path:
  * topic_name: Nombre del tópico
* Parámetros de Query:
  * token: Token JWT de autenticación
* Cuerpo de la Solicitud:
 {  "sender": "string",  "content": "string"}
* Respuesta Exitosa (200):
 {  "message": "Mensaje enviado y replicado"}
* Respuesta de Error (404):
 {  "detail": "Tópico no encontrado"}

### Recibir Mensajes de Tópico
* Endpoint: GET /messages/messages/topic/{topic_name}
* Descripción: Obtiene todos los mensajes de un tópico
* Parámetros de Path:
  * topic_name: Nombre del tópico
* Respuesta Exitosa (200):
 {  "messages": [    {      "sender": "string",      "content": "string",      "timestamp": "string"    }  ]}
* Respuesta de Error (404):
 {  "detail": "Tópico no encontrado"}

### Enviar Mensaje a Cola
* Endpoint: POST /messages/messages/queue/{queue_name}
* Descripción: Envía un mensaje a una cola específica
* Parámetros de Path:
  * queue_name: Nombre de la cola
* Parámetros de Query:
  * token: Token JWT de autenticación
* Cuerpo de la Solicitud:
 {  "sender": "string",  "content": "string"}
* Respuesta Exitosa (200):
 {  "message": "Mensaje enviado a la cola"}
* Respuesta de Error (404):
 {  "detail": "Cola no encontrada"}

### Consumir Mensaje de Cola
* Endpoint: GET /messages/messages/queue/{queue_name}
* Descripción: Consume (lee y elimina) el primer mensaje de una cola
* Parámetros de Path:
  * queue_name: Nombre de la cola
* Parámetros de Query:
  * token: Token JWT de autenticación
* Respuesta Exitosa (200) con mensaje:
 {  "message": {    "sender": "string",    "content": "string",    "timestamp": "string"  }}
* Respuesta Exitosa (200) sin mensajes disponibles:
 {  "message": null}
* Respuesta de Error (404):
 {  "detail": "Cola no encontrada"}

# 3. API gRPC (MOM-MOM)
La API gRPC permite la comunicación entre nodos del clúster MOM para replicación y sincronización de estado.

## 3.1 Definición del Servicio
service MessagingService {  
    rpc ReplicateMessage (MessageRequest) returns (MessageResponse);  
    rpc CreateTopic (TopicRequest) returns (TopicResponse);  
    rpc DeleteTopic (TopicRequest) returns (TopicResponse);  
    rpc ListTopics (EmptyRequest) returns (TopicsListResponse);  
    rpc CreateQueue (QueueRequest) returns (QueueResponse);  
    rpc DeleteQueue (QueueRequest) returns (QueueResponse);  
    rpc ListQueues (EmptyRequest) returns (QueuesListResponse);  
    rpc SendMessageToQueue (QueueMessageRequest) returns (MessageResponse);  
}

## 3.2 Métodos Principales
### ReplicateMessage
* Descripción: Replica un mensaje de tópico a otro nodo
* Solicitud: MessageRequest
  * topic_name: Nombre del tópico
  * sender: Remitente del mensaje
  * content: Contenido del mensaje
* Respuesta: MessageResponse
  * status: Estado de la operación ("SUCCESS", "TOPIC_NOT_FOUND", "ALREADY_PROCESSED")

### CreateTopic
* Descripción: Crea un tópico en un nodo remoto
* Solicitud: TopicRequest
  * name: Nombre del tópico
  * owner: Propietario del tópico
* Respuesta: TopicResponse
  * status: Estado de la operación ("SUCCESS", "ERROR")
  * message: Mensaje descriptivo

### DeleteTopic
* Descripción: Elimina un tópico en un nodo remoto
* Solicitud: TopicRequest
  * name: Nombre del tópico
  * owner: Propietario del tópico (para verificación)
* Respuesta: TopicResponse
  * status: Estado de la operación ("SUCCESS", "ERROR")
  * message: Mensaje descriptivo

### ListTopics
* Descripción: Lista todos los tópicos disponibles en un nodo
* Solicitud: EmptyRequest (sin parámetros)
* Respuesta: TopicsListResponse
  * topics: Lista de nombres de tópicos

### CreateQueue
* Descripción: Crea una cola en un nodo remoto
* Solicitud: QueueRequest
  * name: Nombre de la cola
  * owner: Propietario de la cola
* Respuesta: QueueResponse
  * status: Estado de la operación ("SUCCESS", "ERROR")
  * message: Mensaje descriptivo

### DeleteQueue
* Descripción: Elimina una cola en un nodo remoto
* Solicitud: QueueRequest
  * name: Nombre de la cola
  * owner: Propietario de la cola (para verificación)
* Respuesta: QueueResponse
  * status: Estado de la operación ("SUCCESS", "ERROR")
  * message: Mensaje descriptivo

### ListQueues
* Descripción: Lista todas las colas disponibles en un nodo
* Solicitud: EmptyRequest (sin parámetros)
* Respuesta: QueuesListResponse
  * queues: Lista de nombres de colas

### SendMessageToQueue
* Descripción: Envía un mensaje a una cola en un nodo remoto
* Solicitud: QueueMessageRequest
  * queue_name: Nombre de la cola
  * sender: Remitente del mensaje
  * content: Contenido del mensaje
* Respuesta: MessageResponse
  * status: Estado de la operación ("SUCCESS", "ERROR")

# 4. Ejemplos de Uso
## 4.1 Ejemplo de Flujo Completo (REST)
### Registro de Usuario:
 curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username": "user1", "password": "pass123"}'

### Inicio de Sesión:
 curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "user1", "password": "pass123"}'
 Respuesta: {"token": "eyJ0eXAiOiJKV1QiL..."}

### Crear Tópico:
 curl -X POST "http://localhost:8000/messages/topics?token=eyJ0eXAiOiJKV1QiL..." \
  -H "Content-Type: application/json" \
  -d '{"name": "mi_topico", "owner": "user1"}'

### Enviar Mensaje:
 curl -X POST "http://localhost:8000/messages/messages/topic/mi_topico?token=eyJ0eXAiOiJKV1QiL..." \
  -H "Content-Type: application/json" \
  -d '{"sender": "user1", "content": "Hola Mundo!"}'

### Recibir Mensajes:
 curl -X GET "http://localhost:8000/messages/messages/topic/mi_topico"

## 4.2 Ejemplo de Uso del Cliente gRPC
import grpc
from mom_server.grpc_services import messaging_pb2, messaging_pb2_grpc

### Crear canal gRPC
channel = grpc.insecure_channel('localhost:50051')
stub = messaging_pb2_grpc.MessagingServiceStub(channel)

### Listar tópicos
response = stub.ListTopics(messaging_pb2.EmptyRequest())
print("Tópicos disponibles:", response.topics)

### Crear tópico
topic_request = messaging_pb2.TopicRequest(name='nuevo_topico', owner='system')
response = stub.CreateTopic(topic_request)
print(f"Respuesta: {response.status} - {response.message}")

### Enviar mensaje
message_request = messaging_pb2.MessageRequest(
    topic_name='nuevo_topico',
    sender='user1',
    content='¡Mensaje de prueba!'
)
response = stub.ReplicateMessage(message_request)
print(f"Estado del envío: {response.status}")
