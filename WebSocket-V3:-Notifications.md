# PoC: Migración a WebSockets paralelos

## Resumen del Cambio

### **Estado Actual**

- Usuario se conecta al WebSocket solo cuando entra a un SpaceChat específico

- No hay información de status de conexión de usuarios

- Una conexión WebSocket por chat activo

### **Estado Deseado**

- Usuario se conecta al WebSocket de UserConnection al hacer login

- Usuario se conecta al WebSocket de chat cuando entra a un chat

- Usuario se conecta al WebSocket de Notificaciones al hacer login

- Status de conexión disponible en tiempo real para todos los usuarios

- Notificaciones en tiempo real para reacciones a posts/comentarios

- A lo sumo tres conexiones WebSocket en paralelo por usuario: UserConnection + SpaceChat + Notifications

## Arquitectura Actual vs Nueva

### **Arquitectura Actual**

```mermaid
graph TB
    subgraph "Usuario"
        A[Login] --> B[Navega a Chat]
        B --> C[WS Chat Connection]
    end
    
    subgraph "Backend"
        D[Chat WebSocket Server] --> E[Message Broadcasting]
    end
    
    C <--> D
```

### **Arquitectura Nueva**

```mermaid
graph TB
    subgraph "Usuario"
        A[Login] --> B[WS UserConnection]
        A --> F[WS Notifications]
        A --> C[Navega a Chat]
        C --> D[WS Chat Connection]
    end
    
    subgraph "Backend"
        E[UserConnection Server] --> G[Connection Manager]
        H[Notification Server] --> I[Notification Manager]
        J[Chat WebSocket Server] --> K[Message Broadcasting]
    end
    
    B <--> E
    F <--> H
    D <--> J
```

## Cambios en Backend

```mermaid
graph TB
    subgraph "Client Layer"
        C1[Chat Client]
        C2[Status Client]
        C3[Notification Client]
    end
    
    subgraph "Events Usecase Layer"
        EU[EventsUsecase]
    end
    
    subgraph "Manager Layer"
        HM[HubManager]
        CM[ClientManager]
        UCM[UserConnectionManager]
        NM[NotificationManager]
    end
    
    subgraph "Configuration"
        WC[WebSocketConfig]
    end
    
    subgraph "Domain Layer"
        HUB[Hub]
        CLIENT[Client]
        MSG[Message Types]
        NOTIF[Notification Types]
    end
    
    subgraph "Infrastructure"
        WS[WebSocket Wrapper]
        REPO[Events Repository]
        NOTIF_REPO[Notification Repository]
    end
    
    %% Connections
    C1 --> EU
    C2 --> EU
    C3 --> EU
    EU --> HM
    EU --> UCM
    EU --> NM
    EU --> CM
    EU --> WC
    HM --> HUB
    CM --> CLIENT
    UCM --> CLIENT
    NM --> CLIENT
    EU --> WS
    EU --> REPO
    EU --> NOTIF_REPO
    
    %% Styling
    classDef clientClass fill:#e1f5fe
    classDef usecaseClass fill:#f3e5f5
    classDef managerClass fill:#e8f5e8
    classDef configClass fill:#fff3e0
    classDef domainClass fill:#fce4ec
    classDef infraClass fill:#f1f8e9
    
    class C1,C2,C3 clientClass
    class EU usecaseClass
    class HM,CM,UCM,NM managerClass
    class WC configClass
    class HUB,CLIENT,MSG,NOTIF domainClass
    class WS,REPO,NOTIF_REPO infraClass
```

### Componentes Principales

#### 1. **EventsUsecase** (`events_usecase.go`)

- **Propósito**: Caso de uso principal que orquesta toda la lógica de eventos

- **Responsabilidades**:

  - Manejar conexiones WebSocket para chat en espacios

  - Crear y registrar clientes en el hub

  - Difundir mensajes a espacios específicos

  - Validar contenido de mensajes

  - Delegar conexiones de estado de usuario

  - Delegar conexiones de notificaciones

#### 2. **HubManager** (`hub_manager.go`)

- **Propósito**: Gestor central del hub que coordina todas las conexiones

- **Responsabilidades**:

  - Mantener registro de todos los clientes conectados

  - Manejar registro/desregistro de clientes

  - Difundir mensajes a espacios específicos

  - Enviar mensajes de bienvenida y despedida

  - Coordinar comunicación entre clientes

#### 3. **ClientManager** (`client_manager.go`)

- **Propósito**: Gestor individual para cada conexión de cliente

- **Responsabilidades**:

  - Manejar lectura y escritura de mensajes WebSocket

  - Procesar mensajes entrantes (chat, ping/pong)

  - Validar mensajes de chat

  - Mantener conexión viva con ping/pong

  - Difundir mensajes de chat al espacio

#### 4. **UserConnectionManager** (`user_connection_manager.go`)

- **Propósito**: Gestor del estado online/offline de usuarios

- **Responsabilidades**:

  - Manejar conexiones para estado de usuario

  - Notificar cambios de estado (online/offline)

  - Enviar lista de usuarios conectados

  - Gestionar límites de conexiones

  - Mantener conexiones de estado con ping/pong

#### 5. **NotificationManager** (`notification_manager.go`)

- **Propósito**: Gestor de conexiones WebSocket para notificaciones en tiempo real

- **Responsabilidades**:

  - Manejar conexiones WebSocket de notificaciones por usuario

  - Mantener mapa de conexiones: `map[int]*websocket.Conn` (user_id -> connection)

  - Enviar notificaciones a usuarios específicos cuando están conectados

  - Gestionar límites de conexiones

  - Mantener conexiones vivas con ping/pong

  - Cerrar conexiones anteriores si un usuario se reconecta

#### 6. **NotificationUsecase** (`notification_usecase.go`)

- **Propósito**: Caso de uso para lógica de negocio de notificaciones

- **Responsabilidades**:

  - Crear notificaciones cuando ocurren eventos (reacciones)

  - Persistir notificaciones en MongoDB

  - Emitir notificaciones vía WebSocket si el usuario está conectado

  - Obtener notificaciones de usuario

  - Marcar notificaciones como leídas

  - Obtener contador de notificaciones no leídas

#### 7. **WebSocketConfig** (`config.go`)

- **Propósito**: Configuración centralizada para todos los componentes WebSocket

- **Configuraciones**:

  - Timeouts (WriteWait, PongWait, PingPeriod)

  - Límites de mensaje (MaxMessageSize)

  - Buffer sizes (SendBufferSize)

  - Límites de conexión (MaxConnections)

### Flujo de Conexión de Chat

```mermaid
sequenceDiagram
    participant Client as Chat Client
    participant EU as EventsUsecase
    participant HM as HubManager
    participant CM as ClientManager
    participant Hub as Hub
    
    Client->>EU: HandleConnection()
    EU->>EU: Create WebSocket Upgrader
    EU->>Client: Upgrade to WebSocket
    EU->>EU: CreateClient()
    EU->>EU: RegisterClient()
    EU->>Hub: Register channel
    EU->>CM: NewClientManager()
    EU->>CM: Start ReadPump()
    EU->>CM: Start WritePump()
    HM->>Hub: Process Register
    HM->>Hub: Send welcome message
    Hub->>Client: Join notification
```

### Flujo de Mensaje de Chat

```mermaid
sequenceDiagram
    participant Client as Chat Client
    participant CM as ClientManager
    participant HM as HubManager
    participant Hub as Hub
    participant OtherClients as Other Clients
    
    Client->>CM: Send chat message
    CM->>CM: handleMessage()
    CM->>CM: handleChatMessage()
    CM->>CM: validateChatMessage()
    CM->>CM: broadcastChatMessage()
    CM->>Hub: SpaceBroadcast channel
    HM->>Hub: Process SpaceBroadcast
    HM->>OtherClients: Send to space clients
    OtherClients->>OtherClients: Receive message
```

### Flujo de Estado de Usuario

```mermaid
sequenceDiagram
    participant Client as Status Client
    participant EU as EventsUsecase
    participant UCM as UserConnectionManager
    participant OtherUsers as Other Users
    
    Client->>EU: HandleUserConnection()
    EU->>UCM: HandleConnection()
    UCM->>UCM: Upgrade WebSocket
    UCM->>UCM: Register user connection
    UCM->>Client: Send initial status
    UCM->>Client: Send connected users list
    UCM->>OtherUsers: Broadcast user online
    OtherUsers->>OtherUsers: Update user status
```

### Flujo de Conexión de Notificaciones

```mermaid
sequenceDiagram
    participant Client as Notification Client
    participant EU as EventsUsecase
    participant NM as NotificationManager
    
    Client->>EU: HandleNotificationConnection()
    EU->>NM: HandleConnection()
    NM->>NM: Check max connections
    NM->>NM: Upgrade WebSocket
    NM->>NM: Close existing connection if exists
    NM->>NM: Register user connection
    NM->>NM: Start handleMessages goroutine
    NM->>Client: Connection established
```

### Flujo de Notificación de Reacción

```mermaid
sequenceDiagram
    participant User as User A (Reacts)
    participant Handler as ReactionHandler
    participant RU as ReactionUsecase
    participant Repo as ReactionRepository
    participant NU as NotificationUsecase
    participant NRepo as NotificationRepository
    participant NM as NotificationManager
    participant UserB as User B (Owner, Connected)
    
    User->>Handler: POST /reactions
    Handler->>RU: AddReaction()
    RU->>RU: Validate reaction
    RU->>Repo: AddReaction() → MongoDB
    RU->>RU: Get owner (post/comment.CreatedBy)
    RU->>NU: CreateNotification()
    NU->>NU: Create notification object
    NU->>NRepo: SaveNotification() → MongoDB
    NU->>NM: BroadcastToUser(owner_id)
    NM->>NM: Check if user connected
    alt User B is connected
        NM->>UserB: Send notification via WebSocket
        UserB->>UserB: Receive notification
    else User B not connected
        NM->>NM: Skip (notification persisted)
    end
```

## Cambios en Frontend

```mermaid
graph TB
    subgraph "App Level"
        App[App.tsx]
        AppProvider[AppProvider]
        AppContext[AppContext]
    end
    
    subgraph "WebSocket Hooks"
        useUserConnection[useUserConnection Hook]
        useWebSocket[useWebSocket Hook]
        useNotifications[useNotifications Hook]
    end
    
    subgraph "API Layer"
        websocketAPI[websocket.ts API]
        notificationsAPI[notifications.ts API]
    end
    
    subgraph "Types"
        userConnectionTypes[userConnection.ts]
        chatTypes[Chat Types]
        notificationTypes[notification.ts]
    end
    
    subgraph "UI Components"
        Topbar[Topbar Component]
        UsersList[UsersList Component]
        SpaceChat[SpaceChat Page]
        MessageList[MessageList Component]
        MessageInput[MessageInput Component]
        Notifications[Notifications Component]
    end
    
    subgraph "Pages"
        Space[Space Page]
        Post[Post Page]
        Home[Home Page]
    end
    
    %% Connections
    App --> AppProvider
    AppProvider --> AppContext
    AppContext --> useUserConnection
    AppContext --> useWebSocket
    AppContext --> useNotifications
    
    useUserConnection --> websocketAPI
    useWebSocket --> websocketAPI
    useNotifications --> websocketAPI
    useNotifications --> notificationsAPI
    
    useUserConnection --> userConnectionTypes
    useWebSocket --> chatTypes
    useNotifications --> notificationTypes
    
    AppContext --> Topbar
    AppContext --> UsersList
    AppContext --> Space
    AppContext --> Post
    AppContext --> Home
    AppContext --> Notifications
    
    SpaceChat --> useWebSocket
    SpaceChat --> MessageList
    SpaceChat --> MessageInput
    
    MessageList --> useWebSocket
    MessageInput --> useWebSocket
    
    UsersList --> AppContext
    Topbar --> AppContext
    Notifications --> useNotifications
```

#### **App.tsx**

- **Qué es**: Componente raíz de la aplicación

- **Qué hace**: Configura el routing y envuelve toda la app con AppProvider

- **Cómo funciona**: Renderiza las rutas protegidas y públicas, proporciona el contexto global

#### **AppProvider**

- **Qué es**: Proveedor del contexto global de la aplicación

- **Qué hace**: Maneja el estado global (usuario, espacios, posts) y proporciona funciones compartidas

- **Cómo funciona**: Usa React Context para compartir estado entre todos los componentes hijos

#### **AppContext**

- **Qué es**: Contexto React que contiene el estado global

- **Qué hace**: Expone funciones como `isUserOnline`, `userConnectionStatus`, `fetchData`, etc.

- **Cómo funciona**: Centraliza la lógica de estado y la comparte con todos los componentes que lo necesiten

### **WebSocket Hooks**

#### **useUserConnection Hook**

- **Qué es**: Hook personalizado para manejar la conexión WebSocket de estado de usuarios

- **Qué hace**: Se conecta al WebSocket de UserConnection, maneja estados online/offline de usuarios

- **Cómo funciona**: 

  - Se conecta automáticamente cuando el usuario hace login

  - Escucha mensajes de tipo `user_status`

  - Mantiene un Map con el estado de todos los usuarios

  - Proporciona función `isUserOnline(userId)` para verificar estado

#### **useWebSocket Hook**

- **Qué es**: Hook personalizado para manejar la conexión WebSocket de chat

- **Qué hace**: Se conecta al WebSocket de chat específico de un espacio, maneja mensajes de chat

- **Cómo funciona**:

  - Se conecta cuando el usuario entra a un chat específico

  - Maneja mensajes de tipo `chat` y `join`

  - Previene duplicación de mensajes `join`

  - Proporciona función `sendMessage()` para enviar mensajes

#### **useNotifications Hook**

- **Qué es**: Hook personalizado para manejar la conexión WebSocket de notificaciones

- **Qué hace**: Se conecta al WebSocket de notificaciones, maneja notificaciones en tiempo real

- **Cómo funciona**:

  - Se conecta automáticamente cuando el usuario hace login (si está habilitado)

  - Carga notificaciones iniciales desde el backend vía HTTP

  - Escucha mensajes de tipo `notification` en tiempo real

  - Mantiene estado de notificaciones y contador de no leídas

  - Previene duplicación de notificaciones usando Set de IDs procesados

  - Implementa reconexión automática si se pierde la conexión

  - Proporciona funciones:
    - `markAsRead(notificationId)`: Marca una notificación como leída
    - `markAllAsRead()`: Marca todas las notificaciones como leídas
    - `closeToast()`: Cierra el toast de notificación

- **Estado gestionado**:
  - `notifications`: Array de notificaciones
  - `unreadCount`: Contador de notificaciones no leídas
  - `connectionStatus`: Estado de la conexión WebSocket
  - `isLoading`: Estado de carga inicial
  - `toastNotification`: Notificación actual para mostrar en toast

### **API Layer**

#### **websocket.ts API**

- **Qué es**: Capa de abstracción para crear conexiones WebSocket

- **Qué hace**: Centraliza la creación de conexiones WebSocket con URLs y parámetros correctos

- **Cómo funciona**:

  - `createUserConnectionWebSocket(userId)`: Crea conexión para estado de usuarios

  - `createChatWebSocket(spaceId, userId, username)`: Crea conexión para chat específico

  - `createNotificationWebSocket(userId)`: Crea conexión para notificaciones

  - Maneja la configuración de URLs y parámetros de query

#### **notifications.ts API**

- **Qué es**: Capa de API HTTP para operaciones de notificaciones

- **Qué hace**: Proporciona funciones para interactuar con el backend de notificaciones

- **Funciones**:

  - `getNotifications(userId, limit, offset)`: Obtiene notificaciones del usuario

  - `getUnreadCount(userId)`: Obtiene contador de notificaciones no leídas

  - `markNotificationAsRead(userId, notificationId)`: Marca una notificación como leída

  - `markAllNotificationsAsRead(userId)`: Marca todas las notificaciones como leídas

### **Types**

#### **userConnection.ts**

- **Qué es**: Definiciones de tipos TypeScript para UserConnection

- **Qué hace**: Define interfaces para mensajes y props del WebSocket de UserConnection

- **Cómo funciona**: Asegura type safety en toda la aplicación para UserConnection

#### **Chat Types**

- **Qué es**: Definiciones de tipos TypeScript para Chat WebSocket

- **Qué hace**: Define interfaces para mensajes de chat, datos de mensajes, etc.

- **Cómo funciona**: Asegura type safety para el sistema de chat

#### **notification.ts**

- **Qué es**: Definiciones de tipos TypeScript para Notificaciones

- **Qué hace**: Define interfaces para notificaciones y mensajes de notificación

- **Interfaces principales**:

  ```typescript
  interface Notification {
    id: string;
    type: 'reaction';
    entity_type: 'post' | 'comment';
    entity_id: number;
    post_id?: number;
    user_id: number;
    read: boolean;
    created_at: string;
  }

  interface NotificationMessage {
    type: 'notification';
    data: Notification;
    timestamp: string;
  }
  ```

- **Cómo funciona**: Asegura type safety para el sistema de notificaciones

### **UI Components**

#### **Topbar Component**

- **Qué es**: Barra superior de navegación

- **Qué hace**: Muestra el estado de conexión del usuario actual en el dropdown

- **Cómo funciona**: Usa `userConnectionStatus` del AppContext para mostrar "En línea" o "Desconectado"

#### **UsersList Component**

- **Qué es**: Lista de usuarios de un espacio específico

- **Qué hace**: Muestra usuarios ordenados por estado de conexión (conectados primero)

- **Cómo funciona**:

  - Usa `isUserOnline()` del AppContext para determinar estado

  - Ordena usuarios: conectados primero, luego desconectados

  - Aplica estilos diferentes (grisáceo para desconectados)

  - Muestra "En línea" para usuarios conectados

#### **SpaceChat Page**

- **Qué es**: Página de chat de un espacio específico

- **Qué hace**: Renderiza la interfaz completa de chat

- **Cómo funciona**: Integra MessageList y MessageInput, usa useWebSocket para comunicación

#### **MessageList Component**

- **Qué es**: Lista de mensajes del chat

- **Qué hace**: Muestra mensajes históricos y nuevos mensajes en tiempo real

- **Cómo funciona**: Recibe mensajes del hook useWebSocket y los renderiza

#### **MessageInput Component**

- **Qué es**: Campo de entrada para escribir mensajes

- **Qué hace**: Permite al usuario escribir y enviar mensajes

- **Cómo funciona**: Usa `sendMessage()` del hook useWebSocket para enviar mensajes

#### **Notifications Component**

- **Qué es**: Componente para mostrar notificaciones

- **Qué hace**: Muestra lista de notificaciones y contador de no leídas

- **Cómo funciona**:

  - Usa `useNotifications` hook para obtener notificaciones

  - Muestra toast cuando llega una nueva notificación

  - Permite marcar notificaciones como leídas

  - Muestra contador de notificaciones no leídas

## Flujo de Datos

### **UserConnection WebSocket**

1. **Login** → AppContext → useUserConnection → websocketAPI → UserConnection WS

2. **Estado recibido** → useUserConnection → AppContext → UsersList/Topbar

3. **UI actualizada** con estado en tiempo real

### **Chat WebSocket**

1. **Entrar a chat** → SpaceChat → useWebSocket → websocketAPI → Chat WS

2. **Mensaje recibido** → useWebSocket → MessageList

3. **Mensaje enviado** → MessageInput → useWebSocket → Chat WS

### **Notifications WebSocket**

1. **Login** → AppContext → useNotifications → websocketAPI → Notifications WS

2. **Carga inicial** → useNotifications → notificationsAPI → GET /notifications

3. **Notificación recibida** → useNotifications → Notifications Component → Toast

4. **Reacción creada** → Backend → NotificationManager → WebSocket → useNotifications

5. **UI actualizada** con nueva notificación y contador

## Integración con Reacciones

### Flujo Completo de Notificación de Reacción

```
1. Usuario A reacciona a Post/Comentario de Usuario B
   ↓
2. Frontend: POST /v1/reactions
   ↓
3. Backend: ReactionHandler.AddReaction()
   ↓
4. Backend: ReactionUsecase.AddReaction()
   ↓
5. Backend: Validaciones (usuario existe, entidad existe)
   ↓
6. Backend: ReactionRepository.AddReaction() → MongoDB ✅ PERSISTIDO
   ↓
7. Backend: Obtener owner (post.CreatedBy o comment.CreatedBy)
   ↓
8. Backend: Si owner != reaccionador:
   ↓
9. Backend: NotificationUsecase.CreateNotification()
   ↓
10. Backend: NotificationRepository.SaveNotification() → MongoDB ✅ PERSISTIDO
   ↓
11. Backend: NotificationManager.BroadcastToUser(owner_id)
   ↓
12. Backend: Si usuario está conectado → WebSocket envía notificación
   ↓
13. Frontend (Usuario B): useNotifications recibe mensaje
   ↓
14. Frontend (Usuario B): Actualiza estado, muestra toast, incrementa contador
```

### Reglas de Negocio

- ✅ **Notificar solo si**: El usuario que reacciona NO es el dueño del contenido
- ✅ **Consistencia**: La notificación se crea DESPUÉS de persistir la reacción exitosamente
- ✅ **Persistencia**: Todas las notificaciones se guardan en MongoDB
- ✅ **Tiempo Real**: Si el usuario está conectado, recibe la notificación inmediatamente
- ✅ **Anonimato**: Las reacciones son anónimas, por lo que NO se envía el `user_id` del que reacciona

## Endpoints

### WebSocket

- `GET /v1/ws/spaces/:space_id?user_id={id}&username={name}` - Conexión WebSocket para chat
- `GET /v1/ws/user-connection?user_id={id}` - Conexión WebSocket para estado de usuario
- `GET /v1/ws/notifications?user_id={id}` - Conexión WebSocket para notificaciones

### HTTP - Notificaciones

- `GET /v1/users/:user_id/notifications?limit={limit}&offset={offset}` - Obtener notificaciones
- `GET /v1/users/:user_id/notifications/unread-count` - Obtener contador de no leídas
- `PUT /v1/users/:user_id/notifications/:notification_id/read` - Marcar como leída
- `PUT /v1/users/:user_id/notifications/read-all` - Marcar todas como leídas

## Resumen de Componentes

### Backend

| Componente | Responsabilidad | Ubicación |
|------------|----------------|-----------|
| `EventsUsecase` | Orquesta lógica de eventos | `usecase/events/events_usecase.go` |
| `HubManager` | Gestiona conexiones de chat | `usecase/events/hub_manager.go` |
| `ClientManager` | Maneja conexión individual de chat | `usecase/events/client_manager.go` |
| `UserConnectionManager` | Gestiona estados online/offline | `usecase/events/user_connection_manager.go` |
| `NotificationManager` | Gestiona conexiones de notificaciones | `usecase/events/notification_manager.go` |
| `NotificationUsecase` | Lógica de negocio de notificaciones | `usecase/notification/notification_usecase.go` |
| `EventsHandler` | Handlers HTTP/WebSocket | `handlers/events/events.go` |
| `NotificationHandler` | Handlers HTTP de notificaciones | `handlers/notification/` |
| `EventsRepository` | Persistencia de mensajes de chat | `repositories/postgres/events/` |
| `NotificationRepository` | Persistencia de notificaciones | `repositories/mongo/notification/` |

### Frontend

| Componente | Responsabilidad | Ubicación |
|------------|----------------|-----------|
| `useUserConnection` | Hook para estado de usuario | `hooks/useUserConnection.ts` |
| `useWebSocket` | Hook para chat | `hooks/useWebSocket.ts` |
| `useNotifications` | Hook para notificaciones | `hooks/useNotifications.ts` |
| `createUserConnectionWebSocket` | Factory para UserConnection WS | `api/websocket.ts` |
| `createChatWebSocket` | Factory para Chat WS | `api/websocket.ts` |
| `createNotificationWebSocket` | Factory para Notifications WS | `api/websocket.ts` |
| `Notifications` | Componente de notificaciones | `components/Notifications/Notifications.tsx` |
| `Topbar` | Barra superior con estado | `components/Topbar/Topbar.tsx` |

## Consideraciones de Escalabilidad

### Limitaciones Actuales

- **Conexiones**: Máximo 50 conexiones simultáneas por tipo de WebSocket (configurable)
- **Mensajes**: Máximo 512 bytes por mensaje
- **Notificaciones**: Sin límite de notificaciones por usuario (evaluar en el futuro)

### Mejoras Futuras

1. **Redis Pub/Sub**: Para múltiples instancias del servidor
2. **Queue System**: Para procesar notificaciones de forma asíncrona
3. **Batching**: Agrupar múltiples notificaciones del mismo tipo
4. **Filtros**: Permitir a usuarios configurar qué notificaciones recibir
5. **Push Notifications**: Para usuarios no conectados (FCM, APNS)

