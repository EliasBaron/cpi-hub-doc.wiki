# PoC: Migración a WebSockets paralelos

## Tabla de Contenidos

- [Resumen del Cambio](#-resumen-del-cambio)
- [Arquitectura Actual vs Nueva](#-arquitectura-actual-vs-nueva)
- [Cambios en Backend](#-cambios-en-backend)
- [Cambios en Frontend](#-cambios-en-frontend)
- [Plan de Migración](#-plan-de-migración)
- [Consideraciones de Performance](#-consideraciones-de-performance)

## Resumen del Cambio

### **Estado Actual**
- Usuario se conecta al WebSocket solo cuando entra a un chat específico
- No hay información de status de conexión de usuarios
- Una conexión WebSocket por chat activo

### **Estado Deseado**
- Usuario se conecta al WebSocket de UserConnection al hacer login
- Usuario se conecta al WebSocket de chat cuando entra a un chat
- Status de conexión disponible en tiempo real para todos los usuarios
- Dos conexiones WebSocket por usuario: UserConnection + Chat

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

### **1. Nuevo Servicio: UserConnection Manager**

```go
// internal/websocket/user_connection.go
package websocket

import (
    "encoding/json"
    "log"
    "sync"
    "time"
    
    "github.com/gorilla/websocket"
)

type UserConnectionManager struct {
    connections map[int]*websocket.Conn // user_id -> connection
    userStatus  map[int]bool           // user_id -> online/offline
    mutex       sync.RWMutex
    upgrader    websocket.Upgrader
}

type UserConnectionMessage struct {
    Type     string `json:"type"`
    UserID   int    `json:"user_id"`
    Status   string `json:"status"` // "online" | "offline"
    Username string `json:"username"`
    Timestamp string `json:"timestamp"`
}

func NewUserConnectionManager() *UserConnectionManager {
    return &UserConnectionManager{
        connections: make(map[int]*websocket.Conn),
        userStatus:  make(map[int]bool),
        upgrader: websocket.Upgrader{
            CheckOrigin: func(r *http.Request) bool {
                return true // Configurar según necesidades de seguridad
            },
        },
    }
}

func (ucm *UserConnectionManager) HandleConnection(w http.ResponseWriter, r *http.Request) {
    // Extraer user_id del query parameter
    userIDStr := r.URL.Query().Get("user_id")
    userID, err := strconv.Atoi(userIDStr)
    if err != nil {
        http.Error(w, "Invalid user_id", http.StatusBadRequest)
        return
    }
    
    conn, err := ucm.upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Printf("Error upgrading connection: %v", err)
        return
    }
    
    // Registrar conexión
    ucm.mutex.Lock()
    ucm.connections[userID] = conn
    ucm.userStatus[userID] = true
    ucm.mutex.Unlock()
    
    // Notificar a todos que el usuario está online
    ucm.broadcastUserStatus(userID, "online")
    
    // Manejar mensajes entrantes
    go ucm.handleMessages(userID, conn)
}

func (ucm *UserConnectionManager) handleMessages(userID int, conn *websocket.Conn) {
    defer func() {
        conn.Close()
        ucm.removeConnection(userID)
    }()
    
    for {
        _, _, err := conn.ReadMessage()
        if err != nil {
            log.Printf("Error reading message: %v", err)
            break
        }
        // En este caso, el cliente solo escucha, no envía mensajes
    }
}

func (ucm *UserConnectionManager) removeConnection(userID int) {
    ucm.mutex.Lock()
    delete(ucm.connections, userID)
    ucm.userStatus[userID] = false
    ucm.mutex.Unlock()
    
    // Notificar a todos que el usuario está offline
    ucm.broadcastUserStatus(userID, "offline")
}

func (ucm *UserConnectionManager) broadcastUserStatus(userID int, status string) {
    message := UserConnectionMessage{
        Type:      "user_status",
        UserID:    userID,
        Status:    status,
        Username:  ucm.getUsername(userID), // Implementar según tu lógica
        Timestamp: time.Now().Format(time.RFC3339),
    }
    
    ucm.mutex.RLock()
    defer ucm.mutex.RUnlock()
    
    for id, conn := range ucm.connections {
        if id != userID { // No enviar a sí mismo
            err := conn.WriteJSON(message)
            if err != nil {
                log.Printf("Error sending status message: %v", err)
                delete(ucm.connections, id)
            }
        }
    }
}

func (ucm *UserConnectionManager) GetUserStatus(userID int) bool {
    ucm.mutex.RLock()
    defer ucm.mutex.RUnlock()
    return ucm.userStatus[userID]
}

func (ucm *UserConnectionManager) GetAllUserStatuses() map[int]bool {
    ucm.mutex.RLock()
    defer ucm.mutex.RUnlock()
    
    statuses := make(map[int]bool)
    for userID, status := range ucm.userStatus {
        statuses[userID] = status
    }
    return statuses
}
```

### **2. Nuevas Rutas**

```go
// internal/routes/websocket.go
func SetupWebSocketRoutes(router *gin.RouterGroup, userConnectionManager *websocket.UserConnectionManager) {
    // Ruta existente para chat (modificada)
    router.GET("/v1/ws/spaces/:spaceId", chatHandler)
    
    // Nueva ruta para UserConnection
    router.GET("/v1/ws/user-connection", userConnectionManager.HandleConnection)
}
```

### **3. Modificación del Chat Manager (habría que cambiarle el nombre a algo más abstracto)**

```go
// internal/websocket/chat.go
type ChatManager struct {
    spaceConnections map[int]map[int]*websocket.Conn // space_id -> user_id -> connection
    userConnectionManager *UserConnectionManager // Referencia al manager de UserConnection
    mutex sync.RWMutex
}

func (cm *ChatManager) HandleConnection(w http.ResponseWriter, r *http.Request, spaceID int) {
    // ... código existente ...
    
    // Verificar si el usuario está conectado globalmente
    if !cm.userConnectionManager.GetUserStatus(userID) {
        http.Error(w, "User not connected", http.StatusForbidden)
        return
    }
    
    // ... resto del código existente ...
}
```

## Cambios en Frontend

### **1. Nuevo Hook: useUserConnection**

```typescript
// hooks/useUserConnection.ts
import { useEffect, useRef, useState } from 'react';

interface UserStatus {
  user_id: number;
  status: 'online' | 'offline';
  username: string;
  timestamp: string;
}

interface UserConnectionMessage {
  type: 'user_status';
  user_id: number;
  status: 'online' | 'offline';
  username: string;
  timestamp: string;
}

interface UseUserConnectionProps {
  currentUser: any;
  baseUrl?: string;
}

export const useUserConnection = ({ 
  currentUser, 
  baseUrl = 'ws://localhost:8080/v1/ws'
}: UseUserConnectionProps) => {
  const [userStatuses, setUserStatuses] = useState<Map<number, boolean>>(new Map());
  const [connectionStatus, setConnectionStatus] = useState<'connecting' | 'connected' | 'disconnected'>('disconnected');
  const socketRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    if (!currentUser) return;

    const wsUrl = `${baseUrl}/user-connection?user_id=${currentUser.id}`;
    console.log('Conectando a UserConnection WebSocket:', wsUrl);
    
    setConnectionStatus('connecting');
    socketRef.current = new WebSocket(wsUrl);

    socketRef.current.onopen = () => {
      console.log('Conectado a UserConnection WebSocket');
      setConnectionStatus('connected');
    };

    socketRef.current.onmessage = (event) => {
      try {
        const message: UserConnectionMessage = JSON.parse(event.data);
        
        if (message.type === 'user_status') {
          setUserStatuses(prev => {
            const newMap = new Map(prev);
            newMap.set(message.user_id, message.status === 'online');
            return newMap;
          });
        }
      } catch (error) {
        console.error("Error parseando mensaje de UserConnection:", error);
      }
    };

    socketRef.current.onclose = () => {
      console.log('Desconectado del UserConnection WebSocket');
      setConnectionStatus('disconnected');
    };

    socketRef.current.onerror = (error) => {
      console.error('Error en UserConnection WebSocket:', error);
      setConnectionStatus('disconnected');
    };

    return () => {
      socketRef.current?.close();
    };
  }, [currentUser?.id, baseUrl]);

  const isUserOnline = (userId: number): boolean => {
    return userStatuses.get(userId) || false;
  };

  const getOnlineUsersCount = (): number => {
    return Array.from(userStatuses.values()).filter(status => status).length;
  };

  return { 
    userStatuses, 
    connectionStatus, 
    isUserOnline, 
    getOnlineUsersCount 
  };
};
```

### **2. Modificación del Hook useWebSocket Existente**

```typescript
// hooks/useWebSocket.ts (modificado)
export const useWebSocket = ({ 
  spaceId, 
  currentUser, 
  onJoinMessage,
  baseUrl = 'ws://localhost:8080/v1/ws'
}: UseWebSocketProps) => {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [connectionStatus, setConnectionStatus] = useState<'connecting' | 'connected' | 'disconnected'>('disconnected');
  const socketRef = useRef<WebSocket | null>(null);
  const processedJoins = useRef(new Set<string>());

  useEffect(() => {
    setMessages([]);
    processedJoins.current.clear();

    if (!currentUser || !spaceId) return;

    // Verificar que el usuario esté conectado globalmente
    // Esto se puede hacer con un contexto o prop adicional
    
    const fullName = encodeURIComponent(`${currentUser.name} ${currentUser.last_name}`);
    const wsUrl = `${baseUrl}/spaces/${spaceId}?user_id=${currentUser.id}&username=${fullName}`;
    console.log('Conectando a Chat WebSocket:', wsUrl);
    
    setConnectionStatus('connecting');
    socketRef.current = new WebSocket(wsUrl);

    // ... resto del código existente sin cambios ...
  }, [spaceId, currentUser?.id, onJoinMessage, baseUrl]);

  // ... resto de funciones sin cambios ...
};
```

### **3. Modificación del Componente UsersList**

```typescript
// components/UsersList/UsersList.tsx (modificado)
import React, { useState, useEffect } from 'react';
import { useUserConnection } from '@/hooks/useUserConnection';
import { useAppContext } from '@/context/AppContext';
import './UsersList.css';

interface UsersListProps {
  spaceId: number;
}

export const UsersList: React.FC<UsersListProps> = ({ spaceId }) => {
  const { currentUser } = useAppContext();
  const { isUserOnline, connectionStatus } = useUserConnection({ currentUser });
  const [users, setUsers] = useState<any[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        // Lógica existente para obtener usuarios del espacio
        const response = await getSpaceUsers(spaceId);
        setUsers(response.data);
      } catch (error) {
        console.error('Error fetching users:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchUsers();
  }, [spaceId]);

  if (loading) {
    return <div className="users-list-loading">Cargando usuarios...</div>;
  }

  return (
    <div className="users-list">
      <div className="users-list-header">
        <h3>Usuarios del Espacio</h3>
        <div className="connection-status">
          Status: {connectionStatus === 'connected' ? '🟢' : '🔴'}
        </div>
      </div>
      
      <div className="users-list-content">
        {users.map((user) => (
          <div key={user.id} className="user-item">
            <div className="user-avatar">
              <img src={user.image} alt={user.name} />
              <div className={`status-indicator ${isUserOnline(user.id) ? 'online' : 'offline'}`}>
                {isUserOnline(user.id) ? '🟢' : '🔴'}
              </div>
            </div>
            <div className="user-info">
              <span className="user-name">{user.name} {user.last_name}</span>
              <span className="user-status">
                {isUserOnline(user.id) ? 'En línea' : 'Desconectado'}
              </span>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};
```

### **4. Modificación del AppContext**

```typescript
// context/AppContext.tsx (modificado)
import React, { createContext, useContext, useState, useCallback, useEffect, type ReactNode } from 'react';
import { useLocation } from 'react-router-dom';
import { useUserConnection } from '@/hooks/useUserConnection';
// ... otros imports

interface AppContextType {
  currentUser: User | null;
  selectedSpace: Space | null;
  selectedSpacePosts: Post[];
  isLoading: boolean;
  isFirstLoad: boolean;
  isUsersListCollapsed: boolean;
  // Nuevas propiedades para UserConnection
  isUserOnline: (userId: number) => boolean;
  userConnectionStatus: 'connecting' | 'connected' | 'disconnected';
  fetchData: () => Promise<void>;
  selectSpace: (space: Space) => void;
  goToHome: () => void;
  toggleUsersListCollapse: () => void;
  setCurrentUser: (user: User | null) => void;
  setSelectedSpace: (space: Space | null) => void;
  setSelectedSpacePosts: (posts: Post[] | ((prevPosts: Post[]) => Post[])) => void;
}

export const AppProvider: React.FC<AppProviderProps> = ({ children }) => {
  const [currentUser, setCurrentUser] = useState<User | null>(null);
  // ... otros estados existentes

  // Hook para UserConnection
  const { isUserOnline, connectionStatus: userConnectionStatus } = useUserConnection({ 
    currentUser 
  });

  // ... resto del código existente

  const value = {
    currentUser,
    selectedSpace,
    selectedSpacePosts,
    isLoading,
    isFirstLoad,
    isUsersListCollapsed,
    // Nuevas propiedades
    isUserOnline,
    userConnectionStatus,
    fetchData,
    selectSpace,
    goToHome,
    toggleUsersListCollapse,
    setCurrentUser,
    setSelectedSpace,
    setSelectedSpacePosts,
  };

  return (
    <AppContext.Provider value={value}>
      {children}
    </AppContext.Provider>
  );
};
```

## Plan de Migración

### **Fase 1: Backend - Implementar UserConnection Manager**
1. Crear `UserConnectionManager` en Go
2. Agregar rutas para `/v1/ws/user-connection`
3. Modificar `ChatManager` para verificar UserConnection
4. Testing de conexiones paralelas

### **Fase 2: Frontend - Implementar Hook UserConnection**
1. Crear `useUserConnection` hook
2. Modificar `AppContext` para incluir UserConnection
3. Testing de conexiones paralelas en frontend

### **Fase 3: UI - Mostrar Status en UsersList**
1. Modificar `UsersList` para mostrar status
2. Agregar indicadores visuales (🟢/🔴)
3. Testing de UI

### **Fase 4: Optimización y Testing**
1. Optimizar performance
2. Testing completo del sistema
3. Documentación actualizada

## ⚡ Consideraciones de Performance

### **Backend**
- **Memoria**: `O(n)` donde n = número de usuarios conectados
- **CPU**: Mínimo overhead para broadcasting de UserConnection
- **Red**: Solo mensajes de UserConnection (pequeños)

### **Frontend**
- **Memoria**: `O(n)` para almacenar status de usuarios
- **Conexiones**: 2 WebSockets por usuario (UserConnection + Chat)
- **Rendering**: Re-render solo cuando cambia status

### **Escalabilidad**
- **Usuarios concurrentes**: Limitado por memoria del servidor
- **Espacios**: No afecta el UserConnection Manager
- **Mensajes**: Solo mensajes de chat activo

## 🔧 Configuración de Desarrollo

### **Variables de Entorno**
```bash
# .env.local
VITE_API_BASE_URL=http://localhost:8080
VITE_WS_BASE_URL=ws://localhost:8080/v1/ws
VITE_USER_CONNECTION_WS_URL=ws://localhost:8080/v1/ws/user-connection
```

### **Testing**
```typescript
// tests/hooks/useUserConnection.test.ts
import { renderHook } from '@testing-library/react';
import { useUserConnection } from '@/hooks/useUserConnection';

describe('useUserConnection', () => {
  it('should connect to UserConnection WebSocket', () => {
    const { result } = renderHook(() => useUserConnection({
      currentUser: mockUser
    }));
    
    expect(result.current.connectionStatus).toBe('connecting');
  });
});
```

## Escalabilidad: Agregando Notificaciones en Tiempo Real

Una vez implementado el sistema de WebSocket paralelo con UserConnection, es muy fácil escalarlo para agregar notificaciones en tiempo real. La arquitectura actual es perfecta para esta extensión.

### **Arquitectura Escalada con Notificaciones**

```mermaid
graph TB
    subgraph "Usuario Conectado"
        A[Login] --> B[WS UserConnection]
        A --> C[Navega a Chat]
        C --> D[WS Chat Connection]
        
        B --> E[Status Updates]
        B --> F[Notifications]
        D --> G[Chat Messages]
    end
    
    subgraph "Backend"
        H[UserConnection Manager] --> I[Status Service]
        H --> J[Notification Service]
        K[Chat Manager] --> L[Message Service]
    end
    
    B <--> H
    D <--> K
```

### **¿Por qué esta arquitectura es escalable?**

- ✅ **Una sola conexión** para status + notificaciones
- ✅ **Menos overhead** de conexiones
- ✅ **Fácil implementación** sin cambios arquitectónicos
- ✅ **Escalable** para futuras funcionalidades

## Implementación de Notificaciones

### **1. Extensión del Backend: UserConnectionManager**

```go
// internal/websocket/user_connection.go (extendido)
type UserConnectionMessage struct {
    Type         string        `json:"type"`
    UserID       int           `json:"user_id"`
    Status       string        `json:"status,omitempty"`      // "online" | "offline"
    Username     string        `json:"username,omitempty"`
    Timestamp    string        `json:"timestamp"`
    
    // Nuevos campos para notificaciones
    Notification *Notification `json:"notification,omitempty"`
}

type Notification struct {
    ID           string `json:"id"`
    Title        string `json:"title"`
    Message      string `json:"message"`
    Type         string `json:"type"`        // "post", "comment", "mention", "system"
    SpaceID      int    `json:"space_id,omitempty"`
    PostID       int    `json:"post_id,omitempty"`
    FromUserID   int    `json:"from_user_id,omitempty"`
    FromUsername string `json:"from_username,omitempty"`
    Read         bool   `json:"read"`
    CreatedAt    string `json:"created_at"`
}

// Nuevos métodos para notificaciones
func (ucm *UserConnectionManager) SendNotification(userID int, notification *Notification) {
    message := UserConnectionMessage{
        Type:         "notification",
        UserID:       userID,
        Timestamp:    time.Now().Format(time.RFC3339),
        Notification: notification,
    }
    
    ucm.mutex.RLock()
    conn, exists := ucm.connections[userID]
    ucm.mutex.RUnlock()
    
    if exists && conn != nil {
        err := conn.WriteJSON(message)
        if err != nil {
            log.Printf("Error sending notification: %v", err)
            ucm.removeConnection(userID)
        }
    }
}

func (ucm *UserConnectionManager) BroadcastNotificationToSpace(spaceID int, notification *Notification) {
    // Obtener todos los usuarios del espacio que están conectados
    spaceUsers := ucm.getSpaceUsers(spaceID) // Implementar según tu lógica
    
    for _, userID := range spaceUsers {
        ucm.SendNotification(userID, notification)
    }
}

func (ucm *UserConnectionManager) BroadcastNotificationToAll(notification *Notification) {
    ucm.mutex.RLock()
    defer ucm.mutex.RUnlock()
    
    for userID, conn := range ucm.connections {
        message := UserConnectionMessage{
            Type:         "notification",
            UserID:       userID,
            Timestamp:    time.Now().Format(time.RFC3339),
            Notification: notification,
        }
        
        err := conn.WriteJSON(message)
        if err != nil {
            log.Printf("Error broadcasting notification: %v", err)
            delete(ucm.connections, userID)
        }
    }
}
```

### **2. Extensión del Frontend: useUserConnection Hook**

```typescript
// hooks/useUserConnection.ts (extendido)
interface Notification {
  id: string;
  title: string;
  message: string;
  type: 'post' | 'comment' | 'mention' | 'system';
  space_id?: number;
  post_id?: number;
  from_user_id?: number;
  from_username?: string;
  read: boolean;
  created_at: string;
}

interface UserConnectionMessage {
  type: 'user_status' | 'notification';
  user_id: number;
  status?: 'online' | 'offline';
  username?: string;
  timestamp: string;
  notification?: Notification;
}

export const useUserConnection = ({ 
  currentUser, 
  baseUrl = 'ws://localhost:8080/v1/ws'
}: UseUserConnectionProps) => {
  const [userStatuses, setUserStatuses] = useState<Map<number, boolean>>(new Map());
  const [notifications, setNotifications] = useState<Notification[]>([]);
  const [unreadCount, setUnreadCount] = useState(0);
  const [connectionStatus, setConnectionStatus] = useState<'connecting' | 'connected' | 'disconnected'>('disconnected');
  const socketRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    if (!currentUser) return;

    const wsUrl = `${baseUrl}/user-connection?user_id=${currentUser.id}`;
    socketRef.current = new WebSocket(wsUrl);

    socketRef.current.onmessage = (event) => {
      try {
        const message: UserConnectionMessage = JSON.parse(event.data);
        
        if (message.type === 'user_status') {
          setUserStatuses(prev => {
            const newMap = new Map(prev);
            newMap.set(message.user_id, message.status === 'online');
            return newMap;
          });
        }
        
        if (message.type === 'notification' && message.notification) {
          setNotifications(prev => {
            const newNotifications = [message.notification!, ...prev];
            return newNotifications.slice(0, 50); // Mantener solo las últimas 50
          });
          
          if (!message.notification.read) {
            setUnreadCount(prev => prev + 1);
          }
        }
      } catch (error) {
        console.error("Error parseando mensaje de UserConnection:", error);
      }
    };

    // ... resto del código existente
  }, [currentUser?.id, baseUrl]);

  const markNotificationAsRead = (notificationId: string) => {
    setNotifications(prev => 
      prev.map(notif => 
        notif.id === notificationId 
          ? { ...notif, read: true }
          : notif
      )
    );
    setUnreadCount(prev => Math.max(0, prev - 1));
  };

  const markAllAsRead = () => {
    setNotifications(prev => 
      prev.map(notif => ({ ...notif, read: true }))
    );
    setUnreadCount(0);
  };

  return { 
    userStatuses, 
    connectionStatus, 
    isUserOnline, 
    getOnlineUsersCount,
    // Nuevas funciones para notificaciones
    notifications,
    unreadCount,
    markNotificationAsRead,
    markAllAsRead
  };
};
```

### **3. Componente de Notificaciones**

```typescript
// components/Notifications/Notifications.tsx
import React, { useState } from 'react';
import { useUserConnection } from '@/hooks/useUserConnection';
import { useAppContext } from '@/context/AppContext';
import './Notifications.css';

export const Notifications: React.FC = () => {
  const { currentUser } = useAppContext();
  const { notifications, unreadCount, markNotificationAsRead, markAllAsRead } = useUserConnection({ currentUser });
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div className="notifications-container">
      <button 
        className="notifications-button"
        onClick={() => setIsOpen(!isOpen)}
      >
        🔔 {unreadCount > 0 && <span className="unread-badge">{unreadCount}</span>}
      </button>
      
      {isOpen && (
        <div className="notifications-dropdown">
          <div className="notifications-header">
            <h3>Notificaciones</h3>
            {unreadCount > 0 && (
              <button onClick={markAllAsRead} className="mark-all-read">
                Marcar todas como leídas
              </button>
            )}
          </div>
          
          <div className="notifications-list">
            {notifications.length === 0 ? (
              <div className="no-notifications">No hay notificaciones</div>
            ) : (
              notifications.map(notification => (
                <div 
                  key={notification.id} 
                  className={`notification-item ${!notification.read ? 'unread' : ''}`}
                  onClick={() => markNotificationAsRead(notification.id)}
                >
                  <div className="notification-content">
                    <div className="notification-title">{notification.title}</div>
                    <div className="notification-message">{notification.message}</div>
                    <div className="notification-time">
                      {formatTime(notification.created_at)}
                    </div>
                  </div>
                  {!notification.read && <div className="unread-indicator" />}
                </div>
              ))
            )}
          </div>
        </div>
      )}
    </div>
  );
};
```

## Tipos de Notificaciones Implementables

### **1. Notificaciones de Posts**
```go
// Cuando alguien crea un post en un espacio que sigues
notification := &Notification{
    ID:           generateID(),
    Title:        "Nuevo post",
    Message:      fmt.Sprintf("%s publicó en %s", username, spaceName),
    Type:         "post",
    SpaceID:      spaceID,
    PostID:       postID,
    FromUserID:   userID,
    FromUsername: username,
    Read:         false,
    CreatedAt:    time.Now().Format(time.RFC3339),
}
```

### **2. Notificaciones de Comentarios**
```go
// Cuando alguien comenta en tu post
notification := &Notification{
    ID:           generateID(),
    Title:        "Nuevo comentario",
    Message:      fmt.Sprintf("%s comentó en tu post", username),
    Type:         "comment",
    SpaceID:      spaceID,
    PostID:       postID,
    FromUserID:   userID,
    FromUsername: username,
    Read:         false,
    CreatedAt:    time.Now().Format(time.RFC3339),
}
```

### **3. Notificaciones de Menciones**
```go
// Cuando alguien te menciona en un post o comentario
notification := &Notification{
    ID:           generateID(),
    Title:        "Te mencionaron",
    Message:      fmt.Sprintf("%s te mencionó en un post", username),
    Type:         "mention",
    SpaceID:      spaceID,
    PostID:       postID,
    FromUserID:   userID,
    FromUsername: username,
    Read:         false,
    CreatedAt:    time.Now().Format(time.RFC3339),
}
```

### **4. Notificaciones del Sistema**
```go
// Notificaciones administrativas o del sistema
notification := &Notification{
    ID:        generateID(),
    Title:     "Mantenimiento programado",
    Message:   "El sistema estará en mantenimiento el domingo de 2-4 AM",
    Type:      "system",
    Read:      false,
    CreatedAt: time.Now().Format(time.RFC3339),
}
```

## 🚀 Ventajas de esta Arquitectura Escalada

### **Escalabilidad**
- ✅ **Fácil agregar** nuevos tipos de notificaciones
- ✅ **Una sola conexión** por usuario para múltiples funcionalidades
- ✅ **Broadcasting eficiente** a usuarios específicos o grupos
- ✅ **Escalable horizontalmente** con múltiples servidores

### **Performance**
- ✅ **Menor overhead** de conexiones (2 vs 3 WebSockets)
- ✅ **Mensajes pequeños** y eficientes
- ✅ **Manejo de estado optimizado** en el frontend
- ✅ **Re-render mínimo** solo cuando cambia el estado

### **Mantenibilidad**
- ✅ **Código centralizado** en UserConnectionManager
- ✅ **Fácil debugging** con una sola conexión por funcionalidad
- ✅ **Testing simplificado** con mocks centralizados
- ✅ **Documentación clara** de la arquitectura

## 📋 Plan de Implementación de Notificaciones

### **Fase 1: Backend - Extender UserConnectionManager**
1. Agregar tipos `Notification` y extender `UserConnectionMessage`
2. Implementar métodos `SendNotification`, `BroadcastNotificationToSpace`, etc.
3. Crear sistema de triggers para diferentes eventos
4. Testing de envío de notificaciones

### **Fase 2: Frontend - Extender useUserConnection**
1. Agregar estado de notificaciones al hook existente
2. Implementar funciones `markNotificationAsRead`, `markAllAsRead`
3. Testing de recepción y manejo de notificaciones

### **Fase 3: UI - Componente de Notificaciones**
1. Crear componente `Notifications` con dropdown
2. Integrar con `Topbar` existente
3. Implementar indicadores visuales (badges, estados)
4. Testing de UI y interacciones

### **Fase 4: Funcionalidades Específicas**
1. Implementar notificaciones de posts
2. Implementar notificaciones de comentarios
3. Implementar notificaciones de menciones
4. Implementar notificaciones del sistema

### **Fase 5: Optimización y Persistencia**
1. Agregar persistencia de notificaciones (opcional)
2. Implementar configuración de preferencias
3. Optimizar performance y memoria
4. Testing completo del sistema

## Configuración Adicional

### **Variables de Entorno**
```bash
# .env.local (sin cambios adicionales)
VITE_API_BASE_URL=http://localhost:8080
VITE_WS_BASE_URL=ws://localhost:8080/v1/ws
VITE_USER_CONNECTION_WS_URL=ws://localhost:8080/v1/ws/user-connection
```

### **Testing de Notificaciones**
```typescript
// tests/hooks/useUserConnection.test.ts (extendido)
describe('useUserConnection - Notifications', () => {
  it('should receive notifications', () => {
    const { result } = renderHook(() => useUserConnection({
      currentUser: mockUser
    }));
    
    // Simular mensaje de notificación
    const notificationMessage = {
      type: 'notification',
      user_id: 1,
      timestamp: '2024-01-01T12:00:00Z',
      notification: {
        id: 'notif_123',
        title: 'Test notification',
        message: 'This is a test',
        type: 'post',
        read: false,
        created_at: '2024-01-01T12:00:00Z'
      }
    };
    
    // Simular recepción de mensaje
    // ... lógica de testing
    
    expect(result.current.notifications).toHaveLength(1);
    expect(result.current.unreadCount).toBe(1);
  });
});
```
