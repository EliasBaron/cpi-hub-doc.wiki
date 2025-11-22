# Refactorización: Sistema de Notificaciones Genérico y Escalable

## Resumen del Cambio

### **Problema Actual**

El sistema actual de notificaciones está **hardcodeado** para un solo caso de uso (reacciones):

- Estructura específica: `type`, `entity_type`, `entity_id`, `post_id`
- Backend instancia y persiste notificaciones directamente
- No es escalable para nuevos tipos (comentarios, respuestas, etc.)
- Backend no conoce URLs de frontend (necesarias para redirección)

### **Solución Propuesta**

Sistema de **notificaciones genéricas** donde:

1. **Backend emite eventos genéricos** (no notificaciones específicas)
2. **Frontend transforma eventos en notificaciones** con `title`, `description`, `url`
3. **Frontend envía notificaciones al backend** para persistir
4. **Backend persiste notificaciones genéricas** sin conocer su estructura específica
5. **Sistema escalable** para cualquier tipo de notificación futura

---

## Nueva Arquitectura

### **Flujo General**

```mermaid
graph TB
    subgraph "Backend"
        A[Evento ocurre] --> B[Emitir Evento Genérico]
        B --> C[NotificationManager]
        C --> D[WebSocket Broadcast]
    end
    
    subgraph "Frontend"
        D --> E[useNotifications recibe evento]
        E --> F[Transformar evento a notificación]
        F --> G[Crear notificación con title/description/url]
        G --> H[POST /notifications]
    end
    
    subgraph "Backend"
        H --> I[NotificationHandler]
        I --> J[NotificationUsecase]
        J --> K[NotificationRepository]
        K --> L[MongoDB Persist]
    end
    
    subgraph "Frontend"
        L --> M[Actualizar UI]
        E --> M
    end
```

---

## Nueva Estructura de Datos

### **Notification (Genérica)**

```typescript
// Frontend & Backend
interface Notification {
  id: string;                    // ObjectID de MongoDB
  title: string;                 // Título de la notificación
  description: string;            // Descripción/body
  url?: string;                  // URL opcional para redirección
  to: number;                    // user_id del destinatario
  read: boolean;                 // Si fue leída
  created_at: string;            // Timestamp ISO
}
```

### **Event (Genérico - Backend emite)**

```go
// Backend
type Event struct {
    Type      string                 `json:"type"`       // "reaction_created", "comment_created", etc.
    UserID    int                    `json:"user_id"`    // Usuario que dispara el evento
    TargetUserID int                 `json:"target_user_id"` // Usuario que debe recibir notificación
    Metadata  map[string]interface{} `json:"metadata"`   // Datos específicos del evento
    Timestamp time.Time              `json:"timestamp"`
}
```

**Ejemplo de Event (Reacción)**:
```json
{
  "type": "reaction_created",
  "user_id": 1,
  "target_user_id": 2,
  "metadata": {
    "entity_type": "post",
    "entity_id": 123,
    "action": "like"
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

**Ejemplo de Event (Comentario)**:
```json
{
  "type": "comment_created",
  "user_id": 3,
  "target_user_id": 2,
  "metadata": {
    "post_id": 123,
    "comment_id": 456,
    "is_reply": false
  },
  "timestamp": "2024-01-15T10:35:00Z"
}
```

---

## Componentes Nuevos y Modificados

### Backend (cpi-hub-api)

#### 1. **EventEmitter (NUEVO)** - `usecase/events/event_emitter.go`

**Responsabilidad**: Emitir eventos genéricos sin conocer la estructura de notificaciones

```go
type EventEmitter interface {
    EmitEvent(ctx context.Context, event *domain.Event) error
}

type eventEmitter struct {
    notificationManager domain.NotificationManager
}

func (e *eventEmitter) EmitEvent(ctx context.Context, event *domain.Event) error {
    // Emitir evento vía WebSocket al usuario target
    return e.notificationManager.BroadcastEvent(event.TargetUserID, event)
}
```

**Ubicación**: `internal/core/usecase/events/event_emitter.go`

#### 2. **NotificationManager (MODIFICADO)** - `usecase/events/notification_manager.go`

**Cambios**:
- `BroadcastToUser()` → `BroadcastEvent()` (envía eventos, no notificaciones)
- Ya no crea notificaciones, solo emite eventos genéricos

```go
// ANTES
func (nm *NotificationManager) BroadcastToUser(userID int, notification *domain.Notification) error

// DESPUÉS
func (nm *NotificationManager) BroadcastEvent(userID int, event *domain.Event) error
```

#### 3. **NotificationUsecase (MODIFICADO)** - `usecase/notification/notification_usecase.go`

**Cambios**:
- Elimina `CreateNotification()` que recibía parámetros específicos
- Agrega `SaveNotification()` que recibe notificación genérica del frontend

```go
// ANTES
func (u *notificationUsecase) CreateNotification(ctx context.Context, params dto.CreateNotificationParams) error

// DESPUÉS
func (u *notificationUsecase) SaveNotification(ctx context.Context, notification *domain.Notification) error
```

#### 4. **NotificationHandler (MODIFICADO)** - `handlers/notification/notification_handler.go`

**Cambios**:
- Agrega endpoint `POST /v1/notifications` para recibir notificaciones del frontend
- Mantiene endpoints existentes (GET, PUT, etc.)

```go
func (h *NotificationHandler) CreateNotification(c *gin.Context) {
    var notificationDTO dto.CreateNotificationDTO
    if err := c.ShouldBindJSON(&notificationDTO); err != nil {
        // Error handling
    }
    
    notification := notificationDTO.ToDomain()
    err := h.NotificationUsecase.SaveNotification(c.Request.Context(), notification)
    // Response handling
}
```

#### 5. **ReactionUsecase (MODIFICADO)** - `usecase/reaction/reaction_usecase.go`

**Cambios**:
- Elimina dependencia de `NotificationUsecase`
- Agrega dependencia de `EventEmitter`
- Emite evento genérico en lugar de crear notificación específica

```go
// ANTES
type reactionUsecase struct {
    notificationUsecase NotificationUsecase
}

// DESPUÉS
type reactionUsecase struct {
    eventEmitter EventEmitter
}

// En AddReaction():
if ownerUserID != reaction.UserID {
    event := &domain.Event{
        Type:         "reaction_created",
        UserID:       reaction.UserID,
        TargetUserID: ownerUserID,
        Metadata: map[string]interface{}{
            "entity_type": string(reaction.EntityType),
            "entity_id":   reaction.EntityID,
            "action":      string(reaction.Action),
            "post_id":     postID,
        },
        Timestamp: helpers.GetTime(),
    }
    err = u.eventEmitter.EmitEvent(ctx, event)
}
```

#### 6. **Domain - Event (NUEVO)** - `domain/event.go`

```go
package domain

import "time"

type Event struct {
    Type         string                 `json:"type"`
    UserID       int                    `json:"user_id"`
    TargetUserID int                    `json:"target_user_id"`
    Metadata     map[string]interface{} `json:"metadata"`
    Timestamp    time.Time              `json:"timestamp"`
}
```

#### 7. **Domain - Notification (MODIFICADO)** - `domain/notification.go`

```go
// ANTES
type Notification struct {
    ID         string
    Type       NotificationType
    EntityType EntityType
    EntityID   int
    PostID     *int
    UserID     int
    Read       bool
    CreatedAt  time.Time
}

// DESPUÉS
type Notification struct {
    ID          string
    Title       string
    Description string
    URL         *string  // Opcional
    To          int      // user_id
    Read        bool
    CreatedAt   time.Time
}
```

#### 8. **DTOs (MODIFICADOS)** - `dto/notification.go`

```go
// NUEVO
type CreateNotificationDTO struct {
    Title       string  `json:"title" binding:"required"`
    Description string  `json:"description" binding:"required"`
    URL         *string `json:"url,omitempty"`
    To          int     `json:"to" binding:"required"`
}

// MODIFICADO
type NotificationDTO struct {
    ID          string    `json:"id"`
    Title       string    `json:"title"`
    Description string    `json:"description"`
    URL         *string   `json:"url,omitempty"`
    To          int       `json:"to"`
    Read        bool      `json:"read"`
    CreatedAt   time.Time `json:"created_at"`
}
```

#### 9. **NotificationRepository (MODIFICADO)** - `repositories/mongo/notification/notification_repository.go`

**Cambios**:
- `SaveNotification()` ahora recibe notificación genérica
- Queries actualizados para nueva estructura

```go
// Entity actualizado
type Notification struct {
    ID          primitive.ObjectID `bson:"_id,omitempty"`
    Title       string             `bson:"title"`
    Description string             `bson:"description"`
    URL         *string            `bson:"url,omitempty"`
    To          int                `bson:"to"`
    Read        bool               `bson:"read"`
    CreatedAt   primitive.DateTime `bson:"created_at"`
}
```

### Frontend (cpi-hub-fe)

#### 1. **Event Transformer (NUEVO)** - `utils/notificationTransformer.ts`

**Responsabilidad**: Transformar eventos genéricos en notificaciones con title/description/url

```typescript
import type { Event } from '../types/event';
import type { Notification } from '../types/notification';

export const transformEventToNotification = (
  event: Event,
  currentUserId: number
): Notification | null => {
  // Solo procesar si el evento es para el usuario actual
  if (event.target_user_id !== currentUserId) {
    return null;
  }

  switch (event.type) {
    case 'reaction_created':
      return transformReactionEvent(event);
    case 'comment_created':
      return transformCommentEvent(event);
    case 'comment_reply_created':
      return transformCommentReplyEvent(event);
    default:
      console.warn(`Unknown event type: ${event.type}`);
      return null;
  }
};

const transformReactionEvent = (event: Event): Notification => {
  const { entity_type, entity_id, action, post_id } = event.metadata;
  const entityName = entity_type === 'post' ? 'post' : 'comentario';
  const postId = post_id || entity_id;

  return {
    title: 'Nueva reacción',
    description: `Alguien reaccionó a tu ${entityName}`,
    url: `/post/${postId}`,
    to: event.target_user_id,
    read: false,
    created_at: event.timestamp,
  };
};

const transformCommentEvent = (event: Event): Notification => {
  const { post_id } = event.metadata;

  return {
    title: 'Nuevo comentario',
    description: 'Alguien comentó en tu post',
    url: `/post/${post_id}`,
    to: event.target_user_id,
    read: false,
    created_at: event.timestamp,
  };
};

const transformCommentReplyEvent = (event: Event): Notification => {
  const { post_id, comment_id } = event.metadata;

  return {
    title: 'Respuesta a tu comentario',
    description: 'Alguien respondió a tu comentario',
    url: `/post/${post_id}#comment-${comment_id}`,
    to: event.target_user_id,
    read: false,
    created_at: event.timestamp,
  };
};
```

**Ubicación**: `src/utils/notificationTransformer.ts`

#### 2. **useNotifications Hook (MODIFICADO)** - `hooks/useNotifications.ts`

**Cambios**:
- Recibe eventos genéricos en lugar de notificaciones
- Transforma eventos a notificaciones usando `notificationTransformer`
- Envía notificaciones al backend para persistir

```typescript
// ANTES
socket.onmessage = (event) => {
  const message: NotificationMessage = JSON.parse(event.data);
  if (message.type === 'notification') {
    setNotifications(prev => [message.data, ...prev]);
  }
};

// DESPUÉS
socket.onmessage = async (event) => {
  try {
    const eventData: Event = JSON.parse(event.data);
    
    if (eventData.type && eventData.target_user_id === currentUser.id) {
      // Transformar evento a notificación
      const notification = transformEventToNotification(eventData, currentUser.id);
      
      if (notification) {
        // Persistir en backend
        await createNotification(notification);
        
        // Actualizar estado local
        setNotifications(prev => [notification, ...prev]);
        
        if (!notification.read) {
          setUnreadCount(prev => prev + 1);
          setToastNotification(notification);
        }
      }
    }
  } catch (error) {
    console.error('Error processing event:', error);
  }
};
```

#### 3. **notifications API (MODIFICADO)** - `api/notifications.ts`

**Cambios**:
- Agrega función `createNotification()` para enviar notificaciones al backend

```typescript
// NUEVO
export const createNotification = async (
  notification: Omit<Notification, 'id' | 'created_at'>
): Promise<Notification> => {
  try {
    const response = await api.post('/notifications', notification);
    return response.data;
  } catch (error) {
    console.error('Error creating notification:', error);
    throw error;
  }
};

// Mantener funciones existentes
export const getNotifications = async (...)
export const getUnreadCount = async (...)
export const markNotificationAsRead = async (...)
export const markAllNotificationsAsRead = async (...)
```

#### 4. **Types (MODIFICADOS)** - `types/notification.ts` y `types/event.ts`

```typescript
// types/notification.ts
export interface Notification {
  id: string;
  title: string;
  description: string;
  url?: string;
  to: number;
  read: boolean;
  created_at: string;
}

// types/event.ts (NUEVO)
export interface Event {
  type: string;
  user_id: number;
  target_user_id: number;
  metadata: Record<string, any>;
  timestamp: string;
}

export interface EventMessage {
  type: 'event';
  data: Event;
}
```

#### 5. **Notifications Component (MODIFICADO)** - `components/Notifications/Notifications.tsx`

**Cambios mínimos**:
- Actualizar `getNotificationMessage()` para usar `title` y `description` directamente

```typescript
// ANTES
const getNotificationMessage = (notification: Notification): string => {
  if (notification.type === 'reaction') {
    const entityName = notification.entity_type === 'post' ? 'post' : 'comentario';
    return `Alguien reaccionó a tu ${entityName}`;
  }
  return 'Nueva notificación';
};

// DESPUÉS
// Ya no necesario, usar notification.title y notification.description directamente
```

---

## Nuevo Flujo Completo

### Caso de Uso: Usuario A reacciona al Post del Usuario B

#### Fase 1: Reacción (Sin cambios)

```
1. Usuario A → addReaction() → POST /v1/reactions
2. ReactionHandler → ReactionUsecase.AddReaction()
3. ReactionRepository.AddReaction() → MongoDB ✅
```

#### Fase 2: Emisión de Evento (NUEVO)

```
4. ReactionUsecase verifica: ownerUserID != reaction.UserID
5. ReactionUsecase crea Event:
   {
     type: "reaction_created",
     user_id: 1,
     target_user_id: 2,
     metadata: {
       entity_type: "post",
       entity_id: 123,
       action: "like",
       post_id: 123
     },
     timestamp: time.Now()
   }
6. ReactionUsecase → EventEmitter.EmitEvent()
7. EventEmitter → NotificationManager.BroadcastEvent()
8. NotificationManager busca conexión[2]
9. Si conectado → WebSocket envía Event ✅
```

#### Fase 3: Frontend Transforma Evento (NUEVO)

```
10. useNotifications recibe Event vía WebSocket
11. notificationTransformer.transformEventToNotification(event)
12. Crea Notification:
    {
      title: "Nueva reacción",
      description: "Alguien reaccionó a tu post",
      url: "/post/123",
      to: 2,
      read: false,
      created_at: event.timestamp
    }
```

#### Fase 4: Frontend Persiste Notificación (NUEVO)

```
13. useNotifications → createNotification(notification)
14. POST /v1/notifications
    Payload:
    {
      title: "Nueva reacción",
      description: "Alguien reaccionó a tu post",
      url: "/post/123",
      to: 2
    }
15. NotificationHandler.CreateNotification()
16. NotificationUsecase.SaveNotification()
17. NotificationRepository.SaveNotification() → MongoDB ✅
18. Retorna Notification con ID y created_at
```

#### Fase 5: Frontend Actualiza UI

```
19. useNotifications recibe respuesta del backend
20. setNotifications(prev => [notification, ...prev])
21. setUnreadCount(prev => prev + 1)
22. setToastNotification(notification)
23. UI muestra toast y actualiza badge
```

---

## Diagrama de Secuencia Completo

```mermaid
sequenceDiagram
    participant UA as Usuario A
    participant FE as Frontend
    participant RH as ReactionHandler
    participant RU as ReactionUsecase
    participant EE as EventEmitter
    participant NM as NotificationManager
    participant WS as WebSocket
    participant UB as Usuario B Frontend
    participant NT as NotificationTransformer
    participant API as notifications API
    participant NH as NotificationHandler
    participant NU as NotificationUsecase
    participant NR as NotificationRepository

    UA->>FE: Click "Like"
    FE->>RH: POST /v1/reactions
    RH->>RU: AddReaction()
    RU->>RU: Persist reacción → MongoDB
    
    RU->>RU: Get owner (Usuario B)
    RU->>EE: EmitEvent(reaction_created)
    EE->>NM: BroadcastEvent(2, event)
    NM->>WS: WriteMessage(event)
    
    WS->>UB: onmessage (Event)
    UB->>NT: transformEventToNotification()
    NT->>NT: Crea Notification con title/description/url
    NT-->>UB: Notification
    
    UB->>API: createNotification(notification)
    API->>NH: POST /v1/notifications
    NH->>NU: SaveNotification()
    NU->>NR: SaveNotification() → MongoDB
    NR-->>NU: Notification con ID
    NU-->>NH: Notification
    NH-->>API: Notification
    API-->>UB: Notification
    
    UB->>UB: Actualizar estado local
    UB->>UB: Mostrar toast y badge
```

---

## Ejemplos de Diferentes Tipos de Notificaciones

### 1. Reacción a Post

**Event**:
```json
{
  "type": "reaction_created",
  "user_id": 1,
  "target_user_id": 2,
  "metadata": {
    "entity_type": "post",
    "entity_id": 123,
    "action": "like",
    "post_id": 123
  }
}
```

**Notification generada**:
```json
{
  "title": "Nueva reacción",
  "description": "Alguien reaccionó a tu post",
  "url": "/post/123",
  "to": 2
}
```

### 2. Reacción a Comentario

**Event**:
```json
{
  "type": "reaction_created",
  "user_id": 1,
  "target_user_id": 2,
  "metadata": {
    "entity_type": "comment",
    "entity_id": 456,
    "action": "like",
    "post_id": 123
  }
}
```

**Notification generada**:
```json
{
  "title": "Nueva reacción",
  "description": "Alguien reaccionó a tu comentario",
  "url": "/post/123#comment-456",
  "to": 2
}
```

### 3. Comentario Nuevo

**Event**:
```json
{
  "type": "comment_created",
  "user_id": 3,
  "target_user_id": 2,
  "metadata": {
    "post_id": 123,
    "comment_id": 456,
    "is_reply": false
  }
}
```

**Notification generada**:
```json
{
  "title": "Nuevo comentario",
  "description": "Alguien comentó en tu post",
  "url": "/post/123",
  "to": 2
}
```

### 4. Respuesta a Comentario

**Event**:
```json
{
  "type": "comment_reply_created",
  "user_id": 3,
  "target_user_id": 2,
  "metadata": {
    "post_id": 123,
    "comment_id": 456,
    "parent_comment_id": 789,
    "is_reply": true
  }
}
```

**Notification generada**:
```json
{
  "title": "Respuesta a tu comentario",
  "description": "Alguien respondió a tu comentario",
  "url": "/post/123#comment-789",
  "to": 2
}
```

### 5. Notificación Personalizada (Sin URL)

**Event**:
```json
{
  "type": "system_announcement",
  "user_id": 0,
  "target_user_id": 2,
  "metadata": {
    "message": "Nueva funcionalidad disponible"
  }
}
```

**Notification generada**:
```json
{
  "title": "Anuncio del sistema",
  "description": "Nueva funcionalidad disponible",
  "url": null,
  "to": 2
}
```

---

## Cambios en Endpoints

### Nuevos Endpoints

| Método | Ruta | Handler | Descripción |
|--------|------|---------|-------------|
| POST | `/v1/notifications` | NotificationHandler.CreateNotification | Crear notificación desde frontend |

### Endpoints Modificados

| Método | Ruta | Cambio |
|--------|------|--------|
| GET | `/v1/users/:user_id/notifications` | Retorna nueva estructura (title, description, url) |
| GET | `/v1/users/:user_id/notifications/unread-count` | Sin cambios |
| PUT | `/v1/users/:user_id/notifications/:notification_id/read` | Sin cambios |
| PUT | `/v1/users/:user_id/notifications/read-all` | Sin cambios |

### WebSocket (Modificado)

| Ruta | Cambio |
|------|--------|
| `GET /v1/ws/notifications?user_id={id}` | Ahora emite `Event` en lugar de `Notification` |

---

## Migración de Datos

### Estrategia de Migración

1. **Fase 1**: Implementar nuevo sistema en paralelo
2. **Fase 2**: Migrar notificaciones existentes (opcional)
3. **Fase 3**: Eliminar código antiguo

### Script de Migración (Opcional)

```javascript
// Migrar notificaciones existentes a nuevo formato
db.notifications.find({ type: "reaction" }).forEach(function(notif) {
  const entityName = notif.entity_type === "post" ? "post" : "comentario";
  const postId = notif.post_id || notif.entity_id;
  
  db.notifications.update(
    { _id: notif._id },
    {
      $set: {
        title: "Nueva reacción",
        description: `Alguien reaccionó a tu ${entityName}`,
        url: `/post/${postId}`,
        to: notif.user_id
      },
      $unset: {
        type: "",
        entity_type: "",
        entity_id: "",
        post_id: "",
        user_id: ""
      }
    }
  );
});
```

---

## Ventajas del Nuevo Sistema

### 1. **Escalabilidad**
- ✅ Fácil agregar nuevos tipos de notificaciones
- ✅ No requiere cambios en backend para nuevos tipos
- ✅ Frontend controla la presentación

### 2. **Separación de Responsabilidades**
- ✅ Backend: Emite eventos genéricos
- ✅ Frontend: Transforma eventos en notificaciones con URLs
- ✅ Cada capa hace lo que mejor sabe hacer

### 3. **Flexibilidad**
- ✅ URLs personalizadas por tipo de notificación
- ✅ Títulos y descripciones customizables
- ✅ Soporte para notificaciones sin URL

### 4. **Mantenibilidad**
- ✅ Código más simple y claro
- ✅ Menos acoplamiento entre backend y frontend
- ✅ Fácil testing (transformers son funciones puras)

---

## Resumen de Archivos a Crear/Modificar

### Backend - Nuevos

- `internal/core/domain/event.go`
- `internal/core/usecase/events/event_emitter.go`

### Backend - Modificados

- `internal/core/domain/notification.go` - Nueva estructura genérica
- `internal/core/dto/notification.go` - Nuevos DTOs
- `internal/core/usecase/events/notification_manager.go` - BroadcastEvent()
- `internal/core/usecase/notification/notification_usecase.go` - SaveNotification()
- `internal/core/usecase/reaction/reaction_usecase.go` - EmitEvent()
- `internal/infrastructure/entrypoint/handlers/notification/notification_handler.go` - CreateNotification()
- `internal/infrastructure/adapters/repositories/mongo/notification/notification_repository.go` - Nueva estructura
- `internal/infrastructure/adapters/repositories/mongo/entity/notification_entity.go` - Nueva estructura
- `internal/infrastructure/adapters/repositories/mongo/mapper/notification_mapper.go` - Nuevos mappers

### Frontend - Nuevos

- `src/utils/notificationTransformer.ts`
- `src/types/event.ts`

### Frontend - Modificados

- `src/types/notification.ts` - Nueva estructura
- `src/hooks/useNotifications.ts` - Transformar eventos
- `src/api/notifications.ts` - createNotification()
- `src/components/Notifications/Notifications.tsx` - Usar title/description

---

## Próximos Pasos

1. ✅ Revisar y aprobar diseño
2. Implementar `Event` domain y `EventEmitter`
3. Modificar `NotificationManager` para emitir eventos
4. Actualizar `Notification` domain y DTOs
5. Implementar `notificationTransformer` en frontend
6. Modificar `useNotifications` hook
7. Agregar endpoint `POST /notifications`
8. Actualizar `ReactionUsecase` para emitir eventos
9. Testing end-to-end
10. Migración de datos (opcional)
11. Eliminar código antiguo

---

## Consideraciones Adicionales

### Manejo de Errores

- Si falla la transformación del evento → Log error, no crear notificación
- Si falla la persistencia → Retornar error, frontend puede reintentar
- Si falla el WebSocket → Evento se pierde, pero se puede recuperar vía polling (futuro)

### Performance

- Transformación en frontend es síncrona y rápida
- Persistencia asíncrona no bloquea UI
- Considerar batching de notificaciones si hay muchas

### Testing

- `notificationTransformer`: Funciones puras, fácil de testear
- `EventEmitter`: Mock NotificationManager
- `useNotifications`: Mock WebSocket y API calls

---

## Conclusión

Este nuevo diseño hace el sistema de notificaciones:

- ✅ **Genérico**: No hardcodeado a un caso de uso
- ✅ **Escalable**: Fácil agregar nuevos tipos
- ✅ **Mantenible**: Separación clara de responsabilidades
- ✅ **Flexible**: Frontend controla presentación y URLs
- ✅ **Consistente**: Mantiene tiempo real y persistencia

El sistema permite crecer sin necesidad de modificar el backend cada vez que se agrega un nuevo tipo de notificación.

