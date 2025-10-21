# CPI Hub - Migración a WebSocket Paralelo

Documento técnico detallando los cambios arquitectónicos y de código necesarios para implementar el sistema de WebSocket paralelo con UserConnection.

## 📋 Tabla de Contenidos

- [Resumen del Cambio](#-resumen-del-cambio)
- [Arquitectura Actual vs Nueva](#-arquitectura-actual-vs-nueva)
- [Cambios en Backend](#-cambios-en-backend)
- [Cambios en Frontend](#-cambios-en-frontend)
- [Plan de Migración](#-plan-de-migración)
- [Consideraciones de Performance](#-consideraciones-de-performance)

## 🔄 Resumen del Cambio

### **Estado Actual**
- Usuario se conecta al WebSocket solo cuando entra a un chat específico
- No hay información de status de conexión de usuarios
- Una conexión WebSocket por chat activo

### **Estado Deseado**
- Usuario se conecta al WebSocket de UserConnection al hacer login
- Usuario se conecta al WebSocket de chat cuando entra a un chat
- Status de conexión disponible en tiempo real para todos los usuarios
- Dos conexiones WebSocket por usuario: UserConnection + Chat

## 🏗️ Arquitectura Actual vs Nueva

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

## 🔧 Cambios en Backend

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

### **3. Modificación del Chat Manager**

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

## 💻 Cambios en Frontend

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

## 📋 Plan de Migración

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
