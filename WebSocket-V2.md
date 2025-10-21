# PoC: Migración a WebSockets paralelos

## Resumen del Cambio

### **Estado Actual**
- Usuario se conecta al WebSocket solo cuando entra a un SpaceChat específico
- No hay información de status de conexión de usuarios
- Una conexión WebSocket por chat activo

### **Estado Deseado**
- Usuario se conecta al WebSocket de UserConnection al hacer login
- Usuario se conecta al WebSocket de chat cuando entra a un chat
- Status de conexión disponible en tiempo real para todos los usuarios
- A lo sumo dos conexiones WebSocket en paralelo por usuario: UserConnection + SpaceChat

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
        A --> C[Navega a Chat]
        C --> D[WS Chat Connection]
    end
    
    subgraph "Backend"
        E[UserConnection Server] --> F[Connection Manager]
        G[Chat WebSocket Server] --> H[Message Broadcasting]
    end
    
    B <--> E
    D <--> G
```

## Cambios en Backend

```mermaid
graph TB
    subgraph "Client Layer"
        C1[Chat Client]
        C2[Status Client]
    end
    
    subgraph "Events Usecase Layer"
        EU[EventsUsecase]
    end
    
    subgraph "Manager Layer"
        HM[HubManager]
        CM[ClientManager]
        UCM[UserConnectionManager]
    end
    
    subgraph "Configuration"
        WC[WebSocketConfig]
    end
    
    subgraph "Domain Layer"
        HUB[Hub]
        CLIENT[Client]
        MSG[Message Types]
    end
    
    subgraph "Infrastructure"
        WS[WebSocket Wrapper]
        REPO[Events Repository]
    end
    
    %% Connections
    C1 --> EU
    C2 --> EU
    EU --> HM
    EU --> UCM
    EU --> CM
    EU --> WC
    HM --> HUB
    CM --> CLIENT
    UCM --> CLIENT
    EU --> WS
    EU --> REPO
    
    %% Styling
    classDef clientClass fill:#e1f5fe
    classDef usecaseClass fill:#f3e5f5
    classDef managerClass fill:#e8f5e8
    classDef configClass fill:#fff3e0
    classDef domainClass fill:#fce4ec
    classDef infraClass fill:#f1f8e9
    
    class C1,C2 clientClass
    class EU usecaseClass
    class HM,CM,UCM managerClass
    class WC configClass
    class HUB,CLIENT,MSG domainClass
    class WS,REPO infraClass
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

#### 5. **WebSocketConfig** (`config.go`)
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
    end
    
    subgraph "API Layer"
        websocketAPI[websocket.ts API]
    end
    
    subgraph "Types"
        userConnectionTypes[userConnection.ts]
        chatTypes[Chat Types]
    end
    
    subgraph "UI Components"
        Topbar[Topbar Component]
        UsersList[UsersList Component]
        SpaceChat[SpaceChat Page]
        MessageList[MessageList Component]
        MessageInput[MessageInput Component]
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
    
    useUserConnection --> websocketAPI
    useWebSocket --> websocketAPI
    
    useUserConnection --> userConnectionTypes
    useWebSocket --> chatTypes
    
    AppContext --> Topbar
    AppContext --> UsersList
    AppContext --> Space
    AppContext --> Post
    AppContext --> Home
    
    SpaceChat --> useWebSocket
    SpaceChat --> MessageList
    SpaceChat --> MessageInput
    
    MessageList --> useWebSocket
    MessageInput --> useWebSocket
    
    UsersList --> AppContext
    Topbar --> AppContext
    
    %% WebSocket Connections
    websocketAPI -.->|UserConnection WS| useUserConnection
    websocketAPI -.->|Chat WS| useWebSocket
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

### **API Layer**

#### **websocket.ts API**
- **Qué es**: Capa de abstracción para crear conexiones WebSocket
- **Qué hace**: Centraliza la creación de conexiones WebSocket con URLs y parámetros correctos
- **Cómo funciona**:
  - `createUserConnectionWebSocket(userId)`: Crea conexión para estado de usuarios
  - `createChatWebSocket(spaceId, userId, username)`: Crea conexión para chat específico
  - Maneja la configuración de URLs y parámetros de query

### **Types**

#### **userConnection.ts**
- **Qué es**: Definiciones de tipos TypeScript para UserConnection
- **Qué hace**: Define interfaces para mensajes y props del WebSocket de UserConnection
- **Cómo funciona**: Asegura type safety en toda la aplicación para UserConnection

#### **Chat Types**
- **Qué es**: Definiciones de tipos TypeScript para Chat WebSocket
- **Qué hace**: Define interfaces para mensajes de chat, datos de mensajes, etc.
- **Cómo funciona**: Asegura type safety para el sistema de chat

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

### **Pages**

#### **Space Page**
- **Qué es**: Página principal de un espacio
- **Qué hace**: Muestra posts del espacio y permite crear nuevos posts
- **Cómo funciona**: Usa AppContext para obtener datos del espacio y posts

#### **Post Page**
- **Qué es**: Página de visualización de un post específico
- **Qué hace**: Muestra el post completo con comentarios
- **Cómo funciona**: Usa AppContext para obtener datos del post

#### **Home Page**
- **Qué es**: Página principal de la aplicación
- **Qué hace**: Muestra posts de todos los espacios del usuario
- **Cómo funciona**: Usa AppContext para obtener posts globales

## Flujo de Datos

### **UserConnection WebSocket**
1. **Login** → AppContext → useUserConnection → websocketAPI → UserConnection WS
2. **Estado recibido** → useUserConnection → AppContext → UsersList/Topbar
3. **UI actualizada** con estado en tiempo real

### **Chat WebSocket**
1. **Entrar a chat** → SpaceChat → useWebSocket → websocketAPI → Chat WS
2. **Mensaje recibido** → useWebSocket → MessageList
3. **Mensaje enviado** → MessageInput → useWebSocket → Chat WS
