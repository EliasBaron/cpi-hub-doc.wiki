# Flujo de Notificaciones: Comunicación Frontend-Backend

## Resumen Ejecutivo

Este documento describe el flujo completo del sistema de notificaciones en tiempo real de CPI Hub, desde la creación de una reacción hasta la visualización de la notificación en el frontend. El sistema utiliza WebSockets para notificaciones en tiempo real y MongoDB para persistencia.

---

## Componentes Intervinientes

### Backend (cpi-hub-api)

#### 1. **ReactionHandler** (`handlers/reaction/reaction.go`)
- **Responsabilidad**: Punto de entrada HTTP para operaciones de reacciones
- **Métodos clave**:
  - `AddReaction()`: Recibe request HTTP POST para crear/actualizar reacción
- **Ubicación**: `internal/infrastructure/entrypoint/handlers/reaction/`

#### 2. **ReactionUsecase** (`usecase/reaction/reaction_usecase.go`)
- **Responsabilidad**: Lógica de negocio para reacciones
- **Métodos clave**:
  - `AddReaction()`: Valida, persiste reacción y dispara creación de notificación
- **Dependencias**:
  - `ReactionRepository`: Persistencia en MongoDB
  - `PostRepository`: Validación de posts
  - `CommentRepository`: Validación de comentarios
  - `NotificationUsecase`: Creación de notificaciones
- **Ubicación**: `internal/core/usecase/reaction/`

#### 3. **NotificationUsecase** (`usecase/notification/notification_usecase.go`)
- **Responsabilidad**: Lógica de negocio para notificaciones
- **Métodos clave**:
  - `CreateNotification()`: Crea notificación y la emite vía WebSocket
  - `GetUserNotifications()`: Obtiene notificaciones de un usuario
  - `MarkAsRead()`: Marca notificación como leída
  - `MarkAllAsRead()`: Marca todas como leídas
  - `GetUnreadCount()`: Obtiene contador de no leídas
- **Dependencias**:
  - `NotificationRepository`: Persistencia en MongoDB
  - `NotificationManager`: Emisión vía WebSocket
- **Ubicación**: `internal/core/usecase/notification/`

#### 4. **NotificationManager** (`usecase/events/notification_manager.go`)
- **Responsabilidad**: Gestión de conexiones WebSocket para notificaciones
- **Estructura**:
  - `connections map[int]*websocket.Conn`: Mapa de user_id → conexión WebSocket
  - `mutex sync.RWMutex`: Protección thread-safe
- **Métodos clave**:
  - `HandleConnection()`: Maneja nueva conexión WebSocket
  - `BroadcastToUser()`: Envía notificación a usuario específico si está conectado
  - `handleMessages()`: Mantiene conexión viva con ping/pong
  - `removeConnection()`: Elimina conexión cuando se cierra
- **Ubicación**: `internal/core/usecase/events/`

#### 5. **NotificationRepository** (`repositories/mongo/notification/notification_repository.go`)
- **Responsabilidad**: Persistencia de notificaciones en MongoDB
- **Métodos clave**:
  - `SaveNotification()`: Guarda notificación en MongoDB
  - `GetUserNotifications()`: Obtiene notificaciones de un usuario (paginado)
  - `MarkAsRead()`: Marca una notificación como leída
  - `MarkAllAsRead()`: Marca todas las notificaciones de un usuario como leídas
  - `GetUnreadCount()`: Cuenta notificaciones no leídas
- **Ubicación**: `internal/infrastructure/adapters/repositories/mongo/notification/`

#### 6. **EventsHandler** (`handlers/events/events.go`)
- **Responsabilidad**: Handler HTTP/WebSocket para eventos en tiempo real
- **Métodos clave**:
  - `ConnectNotifications()`: Endpoint para conexión WebSocket de notificaciones
- **Ubicación**: `internal/infrastructure/entrypoint/handlers/events/`

#### 7. **EventsUsecase** (`usecase/events/events_usecase.go`)
- **Responsabilidad**: Orquesta conexiones WebSocket
- **Métodos clave**:
  - `HandleNotificationConnection()`: Delega conexión a NotificationManager
- **Ubicación**: `internal/core/usecase/events/`

### Frontend (cpi-hub-fe)

#### 1. **useNotifications Hook** (`hooks/useNotifications.ts`)
- **Responsabilidad**: Gestión del estado y conexión WebSocket de notificaciones
- **Estado gestionado**:
  - `notifications`: Array de notificaciones
  - `unreadCount`: Contador de notificaciones no leídas
  - `connectionStatus`: Estado de conexión WebSocket
  - `isLoading`: Estado de carga inicial
  - `toastNotification`: Notificación actual para mostrar en toast
- **Funciones**:
  - `markAsRead()`: Marca una notificación como leída
  - `markAllAsRead()`: Marca todas como leídas
  - `closeToast()`: Cierra el toast de notificación
- **Comportamiento**:
  - Carga notificaciones iniciales vía HTTP al montarse
  - Se conecta a WebSocket para recibir notificaciones en tiempo real
  - Previene duplicación usando Set de IDs procesados
  - Implementa reconexión automática si se pierde la conexión
- **Ubicación**: `src/hooks/useNotifications.ts`

#### 2. **Notifications Component** (`components/Notifications/Notifications.tsx`)
- **Responsabilidad**: UI para mostrar notificaciones
- **Funcionalidades**:
  - Muestra dropdown con lista de notificaciones
  - Muestra badge con contador de no leídas
  - Permite marcar notificaciones como leídas
  - Navega al post/comentario al hacer click
  - Muestra estado de conexión WebSocket
- **Ubicación**: `src/components/Notifications/Notifications.tsx`

#### 3. **NotificationToast Component** (`components/NotificationToast/NotificationToast.tsx`)
- **Responsabilidad**: Muestra toast cuando llega una nueva notificación
- **Ubicación**: `src/components/NotificationToast/NotificationToast.tsx`

#### 4. **notifications API** (`api/notifications.ts`)
- **Responsabilidad**: Funciones HTTP para operaciones de notificaciones
- **Funciones**:
  - `getNotifications()`: GET `/users/:user_id/notifications`
  - `getUnreadCount()`: GET `/users/:user_id/notifications/unread-count`
  - `markNotificationAsRead()`: PUT `/users/:user_id/notifications/:notification_id/read`
  - `markAllNotificationsAsRead()`: PUT `/users/:user_id/notifications/read-all`
- **Ubicación**: `src/api/notifications.ts`

#### 5. **websocket API** (`api/websocket.ts`)
- **Responsabilidad**: Factory functions para crear conexiones WebSocket
- **Funciones**:
  - `createNotificationWebSocket()`: Crea conexión WebSocket para notificaciones
- **Ubicación**: `src/api/websocket.ts`

#### 6. **reactions API** (`api/reactions.ts`)
- **Responsabilidad**: Funciones HTTP para operaciones de reacciones
- **Funciones**:
  - `addReaction()`: POST `/reactions` - Crea/actualiza reacción
- **Ubicación**: `src/api/reactions.ts`

---

## Caso de Uso: Notificación de Reacción

### Escenario
**Usuario A** reacciona (like) al **Post #123** creado por **Usuario B**. El sistema debe:
1. Persistir la reacción
2. Crear una notificación para el Usuario B
3. Enviar la notificación en tiempo real si el Usuario B está conectado
4. Mostrar la notificación en el frontend del Usuario B

### Flujo Completo Paso a Paso

#### Fase 1: Usuario A Reacciona (Frontend)

```
1. Usuario A hace click en botón "Like" en el Post #123
   ↓
2. Componente ReactionButtons llama addReaction()
   ↓
3. reactions.ts: addReaction() hace POST /v1/reactions
   Payload:
   {
     user_id: 1,           // Usuario A
     entity_type: "post",
     entity_id: 123,       // Post #123
     action: "like"
   }
```

#### Fase 2: Backend Recibe y Procesa Reacción

```
4. Router → ReactionHandler.AddReaction()
   ↓
5. ReactionHandler valida request y llama ReactionUsecase.AddReaction()
   ↓
6. ReactionUsecase.AddReaction():
   a. Valida que el usuario existe
   b. Valida que el post existe
   c. Busca si ya existe una reacción del usuario para este post
   d. Si existe → Actualiza reacción
      Si no existe → Crea nueva reacción
   e. ReactionRepository.AddReaction() → MongoDB ✅ PERSISTIDO
   ↓
7. ReactionUsecase obtiene el owner del post:
   - PostRepository.Get() → post.CreatedBy = 2 (Usuario B)
   ↓
8. ReactionUsecase verifica:
   - ownerUserID (2) != reaction.UserID (1) ✅
   - notificationUsecase != nil ✅
   ↓
9. ReactionUsecase llama NotificationUsecase.CreateNotification()
   Params:
   {
     NotificationType: "reaction",
     EntityType: "post",
     EntityID: 123,
     PostID: 123,
     OwnerUserID: 2  // Usuario B
   }
```

#### Fase 3: Creación y Persistencia de Notificación

```
10. NotificationUsecase.CreateNotification():
    a. Crea objeto Notification:
       {
         Type: "reaction",
         EntityType: "post",
         EntityID: 123,
         PostID: 123,
         UserID: 2,        // Usuario B (quien recibe)
         Read: false,
         CreatedAt: time.Now()
       }
    ↓
11. NotificationRepository.SaveNotification() → MongoDB
    - Collection: "notifications"
    - Se genera ID automático (ObjectID)
    - Notificación persistida ✅
    ↓
12. NotificationUsecase llama NotificationManager.BroadcastToUser(2, notification)
```

#### Fase 4: Emisión WebSocket (Si Usuario B está conectado)

```
13. NotificationManager.BroadcastToUser():
    a. Busca conexión en mapa: connections[2]
    b. Si existe conexión:
       - Crea NotificationMessageDTO:
         {
           type: "notification",
           data: {
             id: "...",
             type: "reaction",
             entity_type: "post",
             entity_id: 123,
             post_id: 123,
             user_id: 2,
             read: false,
             created_at: "..."
           },
           timestamp: "..."
         }
       - Serializa a JSON
       - conn.WriteMessage(websocket.TextMessage, messageBytes)
       - Notificación enviada vía WebSocket ✅
    c. Si NO existe conexión:
       - Retorna nil (notificación ya está persistida, se puede recuperar después)
```

#### Fase 5: Frontend Usuario B Recibe Notificación

```
14. useNotifications hook (Usuario B):
    a. WebSocket.onmessage recibe evento
    b. Parsea JSON: NotificationMessage
    c. Verifica si ya procesó esta notificación (Set de IDs)
    d. Si no está procesada:
       - Agrega a processedNotificationIds
       - setNotifications(prev => [message.data, ...prev])
       - Si !message.data.read:
          * setUnreadCount(prev => prev + 1)
          * setToastNotification(message.data)  // Muestra toast
```

#### Fase 6: Visualización en UI

```
15. Notifications Component (Usuario B):
    a. Recibe toastNotification del hook
    b. NotificationToast muestra toast con mensaje:
       "Alguien reaccionó a tu post"
    c. Badge en icono de notificaciones se actualiza: unreadCount++
    d. Si usuario abre dropdown:
       - Muestra nueva notificación en la lista
       - Indicador visual de "no leída"
       - Timestamp de creación
```

#### Fase 7: Usuario B Interactúa con Notificación

```
16. Usuario B hace click en la notificación:
    a. Notifications.handleNotificationClick():
       - markAsRead(notification.id)
       - Navega a /post/123
    ↓
17. useNotifications.markAsRead():
    a. Optimistic update:
       - setNotifications(prev => prev.map(...))
       - setUnreadCount(prev => Math.max(0, prev - 1))
    b. HTTP request: PUT /users/2/notifications/:id/read
    ↓
18. Backend: NotificationHandler.MarkAsRead()
    a. NotificationUsecase.MarkAsRead()
    b. NotificationRepository.MarkAsRead() → MongoDB
    c. Actualiza read: true ✅
```

---

## Diagrama de Secuencia Completo

```mermaid
sequenceDiagram
    participant UA as Usuario A (Frontend)
    participant FE_API as reactions.ts
    participant RH as ReactionHandler
    participant RU as ReactionUsecase
    participant RR as ReactionRepository
    participant PR as PostRepository
    participant NU as NotificationUsecase
    participant NR as NotificationRepository
    participant NM as NotificationManager
    participant WS as WebSocket
    participant UB as Usuario B (Frontend)
    participant Hook as useNotifications
    participant UI as Notifications Component

    UA->>FE_API: addReaction(postId, "like")
    FE_API->>RH: POST /v1/reactions
    RH->>RU: AddReaction()
    
    RU->>RU: Validar usuario y post
    RU->>RR: AddReaction() → MongoDB
    RR-->>RU: ✅ Reacción persistida
    
    RU->>PR: Get(postId)
    PR-->>RU: post.CreatedBy = 2
    
    RU->>NU: CreateNotification(ownerUserID=2)
    NU->>NU: Crear objeto Notification
    NU->>NR: SaveNotification() → MongoDB
    NR-->>NU: ✅ Notificación persistida
    
    NU->>NM: BroadcastToUser(2, notification)
    NM->>NM: Buscar conexión[2]
    
    alt Usuario B conectado
        NM->>WS: WriteMessage(notification)
        WS->>UB: onmessage event
        UB->>Hook: Procesar mensaje
        Hook->>Hook: Agregar a notifications[]
        Hook->>Hook: Incrementar unreadCount
        Hook->>Hook: setToastNotification()
        Hook->>UI: toastNotification prop
        UI->>UI: Mostrar toast
        UI->>UI: Actualizar badge
    else Usuario B NO conectado
        NM->>NM: Retornar (notificación ya persistida)
    end
    
    Note over UA,UI: Usuario B puede recuperar notificaciones<br/>vía HTTP cuando se conecte
```

---

## Flujo de Conexión WebSocket de Notificaciones

### Inicialización (Usuario B hace login)

```
1. App se carga, usuario autenticado
   ↓
2. Notifications Component se monta
   ↓
3. useNotifications hook se inicializa
   ↓
4. useEffect carga notificaciones iniciales:
   a. getNotifications(userId, 50, 0) → HTTP GET
   b. getUnreadCount(userId) → HTTP GET
   c. Procesa y agrega IDs a processedNotificationIds
   d. setNotifications(initialNotifications)
   e. setUnreadCount(initialUnreadCount)
   ↓
5. useEffect establece conexión WebSocket:
   a. createNotificationWebSocket(userId)
   b. URL: ws://localhost:8080/v1/ws/notifications?user_id=2
   c. socket.onopen → connectionStatus = 'connected'
   d. socket.onmessage → Procesa notificaciones en tiempo real
   ↓
6. Backend: EventsHandler.ConnectNotifications()
   a. Valida user_id
   b. EventsUsecase.HandleNotificationConnection()
   c. NotificationManager.HandleConnection()
   d. Upgrade HTTP → WebSocket
   e. Registra conexión en mapa: connections[2] = conn
   f. Inicia goroutine handleMessages() para ping/pong
```

### Mantenimiento de Conexión

```
7. NotificationManager.handleMessages():
   a. Configura ping/pong handler
   b. Ticker envía ping cada 54 segundos
   c. Si no hay respuesta pong → cierra conexión
   d. Si conexión se cierra → removeConnection(2)
```

### Reconexión Automática

```
8. Si conexión se pierde:
   a. socket.onclose → connectionStatus = 'disconnected'
   b. setTimeout(3000) → reconnect()
   c. Intenta reconectar automáticamente
```

---

## Modelo de Datos

### Notification (Domain - Backend)

```go
type Notification struct {
    ID         string          // ObjectID de MongoDB (hex)
    Type       NotificationType // "reaction"
    EntityType EntityType      // "post" | "comment"
    EntityID   int             // ID del post o comment
    PostID     *int            // ID del post (si EntityType es comment)
    UserID     int             // Usuario que RECIBE la notificación
    Read       bool            // Si fue leída
    CreatedAt  time.Time       // Timestamp de creación
}
```

### Notification (TypeScript - Frontend)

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
```

### NotificationMessage (WebSocket)

```typescript
interface NotificationMessage {
  type: 'notification';
  data: Notification;
  timestamp: string;
}
```

---

## Endpoints y Rutas

### HTTP Endpoints

| Método | Ruta | Handler | Descripción |
|--------|------|---------|-------------|
| POST | `/v1/reactions` | ReactionHandler.AddReaction | Crear/actualizar reacción |
| GET | `/v1/users/:user_id/notifications` | NotificationHandler.GetNotifications | Obtener notificaciones |
| GET | `/v1/users/:user_id/notifications/unread-count` | NotificationHandler.GetUnreadCount | Contador de no leídas |
| PUT | `/v1/users/:user_id/notifications/:notification_id/read` | NotificationHandler.MarkAsRead | Marcar como leída |
| PUT | `/v1/users/:user_id/notifications/read-all` | NotificationHandler.MarkAllAsRead | Marcar todas como leídas |

### WebSocket Endpoints

| Ruta | Handler | Descripción |
|------|---------|-------------|
| `GET /v1/ws/notifications?user_id={id}` | EventsHandler.ConnectNotifications | Conexión WebSocket para notificaciones |

---

## Reglas de Negocio

### Creación de Notificaciones

1. ✅ **Solo notificar si**: `ownerUserID != reaction.UserID`
   - No se notifica si el usuario reacciona a su propio contenido

2. ✅ **Consistencia**: La notificación se crea DESPUÉS de persistir la reacción
   - Si falla la persistencia de la reacción → NO se crea notificación
   - Si falla la creación de notificación → Se loguea error pero NO falla la reacción

3. ✅ **Persistencia primero**: Siempre se persiste en MongoDB antes de emitir WebSocket
   - Si el usuario no está conectado, la notificación queda guardada
   - Se puede recuperar vía HTTP cuando el usuario se conecte

4. ✅ **Anonimato**: Las reacciones son anónimas
   - La notificación NO incluye `user_id` del que reacciona
   - Solo se incluye `user_id` del que recibe (owner)

### Gestión de Conexiones WebSocket

1. ✅ **Una conexión por usuario**: Si un usuario se reconecta, se cierra la conexión anterior
2. ✅ **Límite de conexiones**: Máximo 50 conexiones simultáneas (configurable)
3. ✅ **Ping/Pong**: Mantiene conexiones vivas, cierra conexiones muertas
4. ✅ **Graceful degradation**: Si falla el WebSocket, la notificación ya está persistida

### Frontend

1. ✅ **Prevención de duplicados**: Usa Set de IDs procesados
2. ✅ **Optimistic updates**: Actualiza UI antes de confirmar con backend
3. ✅ **Reconexión automática**: Intenta reconectar cada 3 segundos si se pierde conexión
4. ✅ **Carga inicial**: Carga notificaciones vía HTTP antes de conectar WebSocket

---

## Consideraciones Técnicas

### Thread Safety (Backend)

- `NotificationManager` usa `sync.RWMutex` para acceso concurrente seguro
- El mapa `connections` está protegido por mutex
- Las operaciones de lectura usan `RLock()` (múltiples lectores)
- Las operaciones de escritura usan `Lock()` (un solo escritor)

### Manejo de Errores

- **Persistencia de reacción falla**: Retorna error, no se crea notificación
- **Persistencia de notificación falla**: Se loguea error, pero la reacción ya está guardada
- **WebSocket falla**: Se loguea error, pero la notificación ya está persistida
- **Frontend recibe error**: Muestra mensaje, pero mantiene estado local

### Performance

- **Carga inicial**: Limita a 50 notificaciones (configurable)
- **Paginación**: Soporta limit/offset para cargar más notificaciones
- **Índices MongoDB**: Recomendado indexar por `user_id`, `read`, `created_at`
- **WebSocket**: Solo envía si el usuario está conectado (no broadcast masivo)

---

## Flujos Alternativos

### Usuario B NO está conectado cuando llega la notificación

```
1. Reacción se persiste ✅
2. Notificación se persiste ✅
3. NotificationManager.BroadcastToUser() → No encuentra conexión
4. Retorna nil (notificación ya está guardada)
5. Cuando Usuario B se conecta:
   a. Carga notificaciones iniciales vía HTTP
   b. Ve la notificación en la lista
   c. Se conecta a WebSocket para futuras notificaciones
```

### Usuario B reacciona a su propio post

```
1. Reacción se persiste ✅
2. ReactionUsecase verifica: ownerUserID == reaction.UserID
3. NO llama NotificationUsecase.CreateNotification()
4. No se crea notificación
```

### Múltiples reacciones al mismo post

```
1. Usuario A reacciona → Notificación creada para Usuario B ✅
2. Usuario C reacciona → Notificación creada para Usuario B ✅
3. Usuario B recibe 2 notificaciones separadas
4. Cada notificación tiene su propio ID y timestamp
```

---

## Resumen de Componentes por Capa

### Backend

| Capa | Componente | Responsabilidad |
|------|-----------|----------------|
| **Entrypoint** | ReactionHandler | Recibe requests HTTP de reacciones |
| **Entrypoint** | EventsHandler | Maneja conexiones WebSocket |
| **Entrypoint** | NotificationHandler | Recibe requests HTTP de notificaciones |
| **Usecase** | ReactionUsecase | Lógica de negocio de reacciones |
| **Usecase** | NotificationUsecase | Lógica de negocio de notificaciones |
| **Usecase** | NotificationManager | Gestión de conexiones WebSocket |
| **Repository** | ReactionRepository | Persistencia de reacciones (MongoDB) |
| **Repository** | NotificationRepository | Persistencia de notificaciones (MongoDB) |
| **Repository** | PostRepository | Validación de posts |
| **Repository** | CommentRepository | Validación de comentarios |

### Frontend

| Capa | Componente | Responsabilidad |
|------|-----------|----------------|
| **Hook** | useNotifications | Estado y lógica de notificaciones |
| **Component** | Notifications | UI de lista de notificaciones |
| **Component** | NotificationToast | UI de toast de notificación |
| **API** | notifications.ts | Funciones HTTP para notificaciones |
| **API** | reactions.ts | Funciones HTTP para reacciones |
| **API** | websocket.ts | Factory para WebSocket |

---

## Conclusión

El sistema de notificaciones implementa un flujo robusto que garantiza:

1. ✅ **Consistencia**: Las notificaciones se persisten antes de emitirse
2. ✅ **Tiempo Real**: Si el usuario está conectado, recibe notificaciones instantáneamente
3. ✅ **Resiliencia**: Si el usuario no está conectado, puede recuperar notificaciones después
4. ✅ **Performance**: Usa WebSocket solo cuando es necesario, HTTP para carga inicial
5. ✅ **UX**: Optimistic updates y prevención de duplicados mejoran la experiencia

El diseño permite escalar fácilmente agregando nuevos tipos de notificaciones (comentarios, menciones, etc.) sin modificar la arquitectura base.

