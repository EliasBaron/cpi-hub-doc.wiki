# CPI Hub - Migración a WebSocket Paralelo

Documento técnico detallando los cambios arquitectónicos y de código necesarios para implementar el sistema de WebSocket paralelo con status de conexión global.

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
- Usuario se conecta al WebSocket global al hacer login
- Usuario se conecta al WebSocket de chat cuando entra a un chat
- Status de conexión disponible en tiempo real para todos los usuarios
- Dos conexiones WebSocket por usuario: Global + Chat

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
        A[Login] --> B[WS Global Connection]
        A --> C[Navega a Chat]
        C --> D[WS Chat Connection]
    end
    
    subgraph "Backend"
        E[Global Status Server] --> F[User Status Manager]
        G[Chat WebSocket Server] --> H[Message Broadcasting]
    end
    
    B <--> E
    D <--> G
```

## 🔧 Cambios en Backend

### **1. Nuevo Servicio: Global Status Manager**

```go
// internal/websocket/global_status.go
package websocket

import (
    "encoding/json"
    "log"
    "sync"
    "time"
    
    "github.com/gorilla/websocket"
)

type GlobalStatusManager struct {
    connections map[int]*websocket.Conn // user_id -> connection
    userStatus  map[int]bool           // user_id -> online/offline
    mutex       sync.RWMutex
    upgrader    websocket.Upgrader
}

type GlobalStatusMessage struct {
    Type     string `json:"type"`
    UserID   int    `json:"user_id"`
    Status   string `json:"status"` // "online" | "offline"
    Username string `json:"username"`
    Timestamp string `json:"timestamp"`
}

func NewGlobalStatusManager() *GlobalStatusManager {
    return &GlobalStatusManager{
        connections: make(map[int]*websocket.Conn),
        userStatus:  make(map[int]bool),
        upgrader: websocket.Upgrader{
            CheckOrigin: func(r *http.Request) bool {
                return true // Configurar según necesidades de seguridad
            },
        },
    }
}

func (gsm *GlobalStatusManager) HandleConnection(w http.ResponseWriter, r *http.Request) {
    // Extraer user_id del query parameter
    userIDStr := r.URL.Query().Get("user_id")
    userID, err := strconv.Atoi(userIDStr)
    if err != nil {
        http.Error(w, "Invalid user_id", http.StatusBadRequest)
        return
    }
    
    conn, err := gsm.upgrader.Upgrade(w, r, nil)
    if err != nil {
        log.Printf("Error upgrading connection: %v", err)
        return
    }
    
    // Registrar conexión
    gsm.mutex.Lock()
    gsm.connections[userID] = conn
    gsm.userStatus[userID] = true
    gsm.mutex.Unlock()
    
    // Notificar a todos que el usuario está online
    gsm.broadcastUserStatus(userID, "online")
    
    // Manejar mensajes entrantes
    go gsm.handleMessages(userID, conn)
}

func (gsm *GlobalStatusManager) handleMessages(userID int, conn *websocket.Conn) {
    defer func() {
        conn.Close()
        gsm.removeConnection(userID)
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

func (gsm *GlobalStatusManager) removeConnection(userID int) {
    gsm.mutex.Lock()
    delete(gsm.connections, userID)
    gsm.userStatus[userID] = false
    gsm.mutex.Unlock()
    
    // Notificar a todos que el usuario está offline
    gsm.broadcastUserStatus(userID, "offline")
}

func (gsm *GlobalStatusManager) broadcastUserStatus(userID int, status string) {
    message := GlobalStatusMessage{
        Type:      "user_status",
        UserID:    userID,
        Status:    status,
        Username:  gsm.getUsername(userID), // Implementar según tu lógica
        Timestamp: time.Now().Format(time.RFC3339),
    }
    
    gsm.mutex.RLock()
    defer gsm.mutex.RUnlock()
    
    for id, conn := range gsm.connections {
        if id != userID { // No enviar a sí mismo
            err := conn.WriteJSON(message)
            if err != nil {
                log.Printf("Error sending status message: %v", err)
                delete(gsm.connections, id)
            }
        }
    }
}

func (gsm *GlobalStatusManager) GetUserStatus(userID int) bool {
    gsm.mutex.RLock()
    defer gsm.mutex.RUnlock()
    return gsm.userStatus[userID]
}

func (gsm *GlobalStatusManager) GetAllUserStatuses() map[int]bool {
    gsm.mutex.RLock()
    defer gsm.mutex.RUnlock()
    
    statuses := make(map[int]bool)
    for userID, status := range gsm.userStatus {
        statuses[userID] = status
    }
    return statuses
}
```

### **2. Nuevas Rutas**

```go
// internal/routes/websocket.go
func SetupWebSocketRoutes(router *gin.RouterGroup, globalStatusManager *websocket.GlobalStatusManager) {
    // Ruta existente para chat (modificada)
    router.GET("/v1/ws/spaces/:spaceId", chatHandler)
    
    // Nueva ruta para status global
    router.GET("/v1/ws/global-status", globalStatusManager.HandleConnection)
}
```

### **3. Modificación del Chat Manager**

```go
// internal/websocket/chat.go
type ChatManager struct {
    spaceConnections map[int]map[int]*websocket.Conn // space_id -> user_id -> connection
    globalStatusManager *GlobalStatusManager // Referencia al manager global
    mutex sync.RWMutex
}

func (cm *ChatManager) HandleConnection(w http.ResponseWriter, r *http.Request, spaceID int) {
    // ... código existente ...
    
    // Verificar si el usuario está online globalmente
    if !cm.globalStatusManager.GetUserStatus(userID) {
        http.Error(w, "User not online", http.StatusForbidden)
        return
    }
    
    // ... resto del código existente ...
}
```

## 💻 Cambios en Frontend

### **1. Nuevo Hook: useGlobalStatus**

```typescript
// hooks/useGlobalStatus.ts
import { useEffect, useRef, useState } from 'react';

interface UserStatus {
  user_id: number;
  status: 'online' | 'offline';
  username: string;
  timestamp: string;
}

interface GlobalStatusMessage {
  type: 'user_status';
  user_id: number;
  status: 'online' | 'offline';
  username: string;
  timestamp: string;
}

interface UseGlobalStatusProps {
  currentUser: any;
  baseUrl?: string;
}

export const useGlobalStatus = ({ 
  currentUser, 
  baseUrl = 'ws://localhost:8080/v1/ws'
}: UseGlobalStatusProps) => {
  const [userStatuses, setUserStatuses] = useState<Map<number, boolean>>(new Map());
  const [connectionStatus, setConnectionStatus] = useState<'connecting' | 'connected' | 'disconnected'>('disconnected');
  const socketRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    if (!currentUser) return;

    const wsUrl = `${baseUrl}/global-status?user_id=${currentUser.id}`;
    console.log('Conectando a Global Status WebSocket:', wsUrl);
    
    setConnectionStatus('connecting');
    socketRef.current = new WebSocket(wsUrl);

    socketRef.current.onopen = () => {
      console.log('Conectado a Global Status WebSocket');
      setConnectionStatus('connected');
    };

    socketRef.current.onmessage = (event) => {
      try {
        const message: GlobalStatusMessage = JSON.parse(event.data);
        
        if (message.type === 'user_status') {
          setUserStatuses(prev => {
            const newMap = new Map(prev);
            newMap.set(message.user_id, message.status === 'online');
            return newMap;
          });
        }
      } catch (error) {
        console.error("Error parseando mensaje de status:", error);
      }
    };

    socketRef.current.onclose = () => {
      console.log('Desconectado del Global Status WebSocket');
      setConnectionStatus('disconnected');
    };

    socketRef.current.onerror = (error) => {
      console.error('Error en Global Status WebSocket:', error);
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
import { useGlobalStatus } from '@/hooks/useGlobalStatus';
import { useAppContext } from '@/context/AppContext';
import './UsersList.css';

interface UsersListProps {
  spaceId: number;
}

export const UsersList: React.FC<UsersListProps> = ({ spaceId }) => {
  const { currentUser } = useAppContext();
  const { isUserOnline, connectionStatus } = useGlobalStatus({ currentUser });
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
import { useGlobalStatus } from '@/hooks/useGlobalStatus';
// ... otros imports

interface AppContextType {
  currentUser: User | null;
  selectedSpace: Space | null;
  selectedSpacePosts: Post[];
  isLoading: boolean;
  isFirstLoad: boolean;
  isUsersListCollapsed: boolean;
  // Nuevas propiedades para status global
  isUserOnline: (userId: number) => boolean;
  globalConnectionStatus: 'connecting' | 'connected' | 'disconnected';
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

  // Hook para status global
  const { isUserOnline, connectionStatus: globalConnectionStatus } = useGlobalStatus({ 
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
    globalConnectionStatus,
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

### **Fase 1: Backend - Implementar Global Status Manager**
1. Crear `GlobalStatusManager` en Go
2. Agregar rutas para `/v1/ws/global-status`
3. Modificar `ChatManager` para verificar status global
4. Testing de conexiones paralelas

### **Fase 2: Frontend - Implementar Hook Global**
1. Crear `useGlobalStatus` hook
2. Modificar `AppContext` para incluir status global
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
- **CPU**: Mínimo overhead para broadcasting de status
- **Red**: Solo mensajes de status (pequeños)

### **Frontend**
- **Memoria**: `O(n)` para almacenar status de usuarios
- **Conexiones**: 2 WebSockets por usuario (Global + Chat)
- **Rendering**: Re-render solo cuando cambia status

### **Escalabilidad**
- **Usuarios concurrentes**: Limitado por memoria del servidor
- **Espacios**: No afecta el Global Status Manager
- **Mensajes**: Solo mensajes de chat activo

## 🔧 Configuración de Desarrollo

### **Variables de Entorno**
```bash
# .env.local
VITE_API_BASE_URL=http://localhost:8080
VITE_WS_BASE_URL=ws://localhost:8080/v1/ws
VITE_GLOBAL_STATUS_WS_URL=ws://localhost:8080/v1/ws/global-status
```

### **Testing**
```typescript
// tests/hooks/useGlobalStatus.test.ts
import { renderHook } from '@testing-library/react';
import { useGlobalStatus } from '@/hooks/useGlobalStatus';

describe('useGlobalStatus', () => {
  it('should connect to global status WebSocket', () => {
    const { result } = renderHook(() => useGlobalStatus({
      currentUser: mockUser
    }));
    
    expect(result.current.connectionStatus).toBe('connecting');
  });
});
```
