# WebSocket V1 (Entrega 2)

## Tabla de Contenidos

- [Arquitectura WebSocket](#-arquitectura-websocket)
- [Implementación Frontend](#-implementación-frontend)
- [Flujo de Conexión](#-flujo-de-conexión)
- [Tipos de Mensajes](#-tipos-de-mensajes)
- [Gestión de Estado](#-gestión-de-estado)
- [Manejo de Errores](#-manejo-de-errores)
- [Optimizaciones](#-optimizaciones)

## Arquitectura WebSocket

```mermaid
graph TB
    subgraph "Frontend"
        A[useWebSocket Hook] --> B[MessageList]
        A --> C[MessageInput]
        A --> D[JoinNotifications]
        A --> E[Connection Status]
    end
    
    subgraph "Backend"
        F[WebSocket Server] --> G[Connection Manager]
        G --> H[Message Broker]
        H --> I[Broadcast Service]
    end
    
    A <-->|WebSocket Connection| F
    C -->|HTTP POST| J[HTTP API]
    J --> F
    
    style A fill:#e3f2fd
    style F fill:#e8f5e8
    style H fill:#fff3e0
```

### ¿Qué hace cada componente?

**Frontend:**
- **useWebSocket Hook**: Maneja la conexión WebSocket, recibe mensajes y controla el estado de conexión
- **MessageList**: Muestra todos los mensajes del chat (históricos + nuevos)
- **MessageInput**: Permite escribir y enviar mensajes nuevos
- **JoinNotifications**: Muestra notificaciones cuando alguien se une al chat
- **Connection Status**: Indica si estamos conectados, conectando o desconectados

**Backend:**
- **WebSocket Server**: Escucha conexiones de clientes y mantiene las conexiones activas
- **Connection Manager**: Gestiona quién está conectado a cada espacio de chat
- **Message Broker**: Procesa los mensajes que llegan y decide a quién enviarlos
- **Broadcast Service**: Envía mensajes a todos los usuarios conectados al mismo espacio

## 🧩 Explicación Detallada de Componentes

### Frontend Components

#### **MessageList**
- **¿Qué es?**: Componente que muestra todos los mensajes del chat
- **¿Qué hace?**: 
  - Carga mensajes históricos desde la base de datos (HTTP)
  - Muestra mensajes nuevos que llegan via WebSocket
  - Maneja scroll automático a mensajes nuevos
  - Permite cargar mensajes anteriores con paginación
- **¿Cómo funciona?**: Combina dos fuentes de datos: mensajes guardados en BD + mensajes en tiempo real

#### **JoinNotifications**
- **¿Qué es?**: Sistema de notificaciones temporales
- **¿Qué hace?**:
  - Muestra cuando alguien se une al chat
  - Aparece como una notificación flotante
  - Se auto-elimina después de 3 segundos
  - Evita mostrar la misma notificación múltiples veces
- **¿Cómo funciona?**: Recibe eventos de "join" y los convierte en notificaciones visuales

#### **Connection Status**
- **¿Qué es?**: Estado de la conexión WebSocket
- **¿Qué hace?**:
  - Indica si estamos conectando, conectados o desconectados
  - Permite mostrar indicadores visuales al usuario
  - Facilita el manejo de errores de conexión
- **Estados posibles**: `'connecting'` | `'connected'` | `'disconnected'`

#### **MessageInput**
- **¿Qué es?**: Campo de texto para escribir mensajes
- **¿Qué hace?**:
  - Permite escribir mensajes nuevos
  - Envía mensajes via HTTP POST (no WebSocket)
  - Valida que el mensaje no esté vacío
  - Maneja estados de carga durante el envío
- **¿Cómo funciona?**: HTTP POST → Backend procesa → WebSocket distribuye

### Backend Components

#### **WebSocket Server**
- **¿Qué es?**: Servidor que maneja conexiones WebSocket
- **¿Qué hace?**:
  - Escucha conexiones entrantes de clientes
  - Mantiene conexiones activas con cada cliente
  - Recibe mensajes de los clientes conectados
  - Envía mensajes a clientes específicos o grupos
- **¿Cómo funciona?**: Mantiene un pool de conexiones activas por espacio de chat

#### **Connection Manager**
- **¿Qué es?**: Gestor de conexiones por espacio
- **¿Qué hace?**:
  - Registra qué usuarios están conectados a cada espacio
  - Maneja cuando un usuario se conecta/desconecta
  - Mantiene lista de usuarios activos por espacio
  - Notifica cuando alguien se une o sale
- **¿Cómo funciona?**: Mapa de `spaceId` → `lista de usuarios conectados`

#### **Message Broker**
- **¿Qué es?**: Procesador central de mensajes
- **¿Qué hace?**:
  - Recibe mensajes enviados por usuarios
  - Valida y procesa el contenido del mensaje
  - Decide a qué usuarios enviar el mensaje
  - Maneja diferentes tipos de mensajes (chat, join, etc.)
- **¿Cómo funciona?**: HTTP POST → Validación → Decisión de distribución

#### **Broadcast Service**
- **¿Qué es?**: Servicio de distribución de mensajes
- **¿Qué hace?**:
  - Envía mensajes a todos los usuarios conectados al mismo espacio
  - Maneja la distribución en tiempo real
  - Asegura que todos reciban el mensaje
  - Maneja errores de envío
- **¿Cómo funciona?**: Toma lista de usuarios conectados → Envía mensaje a cada uno


## Implementación Frontend

### Hook useWebSocket

```typescript
// hooks/useWebSocket.ts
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

    const fullName = encodeURIComponent(`${currentUser.name} ${currentUser.last_name}`);
    const wsUrl = `${baseUrl}/spaces/${spaceId}?user_id=${currentUser.id}&username=${fullName}`;
    
    setConnectionStatus('connecting');
    socketRef.current = new WebSocket(wsUrl);

    socketRef.current.onopen = () => {
      setConnectionStatus('connected');
    };

    socketRef.current.onmessage = (event) => {
      const message = JSON.parse(event.data);
      // Procesar mensaje
    };

    socketRef.current.onclose = () => {
      setConnectionStatus('disconnected');
    };

    return () => {
      socketRef.current?.close();
    };
  }, [spaceId, currentUser?.id]);

  return { messages, connectionStatus, sendMessage, reconnect };
};
```

### URL de Conexión WebSocket

```typescript
// Formato de URL
const wsUrl = `ws://localhost:8080/v1/ws/spaces/${spaceId}?user_id=${userId}&username=${encodedUsername}`;

// Ejemplo real
// ws://localhost:8080/v1/ws/spaces/123?user_id=456&username=Juan%20Perez
```

## Flujo de Conexión

```mermaid
sequenceDiagram
    participant C as Chat Component
    participant H as useWebSocket Hook
    participant WS as WebSocket Server
    participant B as Backend API
    
    C->>H: Inicializar hook
    H->>WS: WebSocket Connect
    WS->>H: Connection Opened
    H->>C: Status: 'connected'
    
    Note over C,B: Usuario envía mensaje
    C->>B: HTTP POST /ws/spaces/{id}/chat
    B->>WS: Procesar mensaje
    WS->>H: Broadcast mensaje
    H->>C: Actualizar MessageList
    
    Note over C,B: Usuario sale del chat
    C->>H: Component unmount
    H->>WS: WebSocket Close
    WS->>H: Connection Closed
```

### Estados de Conexión

```typescript
type ConnectionStatus = 'connecting' | 'connected' | 'disconnected';

// Estados posibles:
// - 'connecting': Estableciendo conexión
// - 'connected': Conexión activa
// - 'disconnected': Conexión perdida o cerrada
```

## Tipos de Mensajes

### Estructura de Mensajes

```typescript
interface ChatMessage {
  type: 'chat' | 'join';
  data: ChatMessageData;
  timestamp: string;
  user_id: number;
  space_id: number;
  username: string;
}

interface ChatMessageData {
  id: string;
  content: string;
  user_id: number;
  username: string;
  space_id: number;
  timestamp: string;
  image?: string;
}
```

### Mensajes de Chat

```typescript
// Mensaje de chat normal
{
  type: 'chat',
  data: {
    id: 'msg_123',
    content: 'Hola a todos!',
    user_id: 456,
    username: 'Juan Perez',
    space_id: 123,
    timestamp: '2024-01-01T12:00:00Z',
    image: 'https://example.com/avatar.jpg'
  },
  timestamp: '2024-01-01T12:00:00Z',
  user_id: 456,
  space_id: 123,
  username: 'Juan Perez'
}
```

### Mensajes de Join

```typescript
// Mensaje cuando alguien se une al chat
{
  type: 'join',
  data: {
    id: 'join_456',
    content: '',
    user_id: 456,
    username: 'Juan Perez',
    space_id: 123,
    timestamp: '2024-01-01T12:00:00Z'
  },
  timestamp: '2024-01-01T12:00:00Z',
  user_id: 456,
  space_id: 123,
  username: 'Juan Perez'
}
```

## Gestión de Estado

### Procesamiento de Mensajes

```typescript
socketRef.current.onmessage = (event) => {
  try {
    const rawData = JSON.parse(event.data);
    let message: ChatMessage;

    // Manejar diferentes formatos de datos
    if (typeof rawData === 'string') {
      message = JSON.parse(rawData) as ChatMessage;
    } else {
      message = rawData as ChatMessage;
    }

    // Procesar mensajes de join
    if (message.type === 'join') {
      const joinKey = `${message.user_id}-${message.space_id}-${message.username}`;
      
      // Evitar duplicados
      if (processedJoins.current.has(joinKey)) {
        return;
      }
      processedJoins.current.add(joinKey);
      
      const messageId = `join-${message.user_id}-${Date.now()}`;
      onJoinMessage(messageId, message.username);
      return;
    }

    // Procesar mensajes de chat
    if (message.type === 'chat' && message.data?.content) {
      setMessages((prevMessages) => [...prevMessages, message]);
    }
  } catch (error) {
    console.error("Error parseando mensaje:", error);
  }
};
```

### Deduplicación de Mensajes

```typescript
// Set para evitar mensajes duplicados
const processedJoins = useRef(new Set<string>());

// Clave única para cada join
const joinKey = `${message.user_id}-${message.space_id}-${message.username}`;

// Verificar si ya fue procesado
if (processedJoins.current.has(joinKey)) {
  return; // Ignorar mensaje duplicado
}
```

## Manejo de Errores

### Reconexión Automática

```typescript
const reconnect = () => {
  if (socketRef.current) {
    socketRef.current.close();
  }
  // El useEffect se ejecutará automáticamente para reconectar
};

// Manejo de errores
socketRef.current.onerror = (error) => {
  console.error('Error en WebSocket:', error);
  setConnectionStatus('disconnected');
};
```

### Estados de Error

```typescript
// Estados posibles del WebSocket
socketRef.current.onopen = () => {
  console.log('Conectado al WebSocket');
  setConnectionStatus('connected');
};

socketRef.current.onclose = () => {
  console.log('Desconectado del WebSocket');
  setConnectionStatus('disconnected');
};

socketRef.current.onerror = (error) => {
  console.error('Error en WebSocket:', error);
  setConnectionStatus('disconnected');
};
```

## Optimizaciones

### Limpieza de Recursos

```typescript
useEffect(() => {
  // ... lógica de conexión

  return () => {
    // Cleanup automático al desmontar componente
    socketRef.current?.close();
  };
}, [spaceId, currentUser?.id]);
```

### Envío de Mensajes

```typescript
const sendMessage = (message: any) => {
  if (socketRef.current?.readyState === WebSocket.OPEN) {
    socketRef.current.send(JSON.stringify(message));
  } else {
    console.warn('WebSocket no está conectado');
  }
};
```

### Notificaciones Temporales

```typescript
// JoinNotifications.tsx
export const JoinNotifications = ({ joinMessages, onRemoveJoinMessage }) => {
  const joinTimeouts = useRef(new Map<string, NodeJS.Timeout>());

  useEffect(() => {
    joinMessages.forEach((joinMsg) => {
      const timeout = setTimeout(() => {
        onRemoveJoinMessage(joinMsg.id);
      }, 3000); // Auto-eliminar después de 3 segundos
      
      joinTimeouts.current.set(joinMsg.id, timeout);
    });

    return () => {
      joinTimeouts.current.forEach(timeout => clearTimeout(timeout));
    };
  }, [joinMessages]);
};
```

## Configuración

### Variables de Entorno

```bash
# .env.local
VITE_WS_BASE_URL=ws://localhost:8080/v1/ws
```

### Configuración del Hook

```typescript
const { messages, connectionStatus, sendMessage, reconnect } = useWebSocket({
  spaceId: "123",
  currentUser: user,
  onJoinMessage: showJoinMessage,
  baseUrl: process.env.VITE_WS_BASE_URL || 'ws://localhost:8080/v1/ws'
});
```

## Monitoreo

### Logs de Debug

```typescript
// En desarrollo
if (process.env.NODE_ENV === 'development') {
  console.log('Conectando a WebSocket:', wsUrl);
  console.log('Estado de conexión:', connectionStatus);
  console.log('Mensajes recibidos:', messages.length);
}
```

### Métricas de Conexión

```typescript
// Contar mensajes por tipo
const chatMessages = messages.filter(msg => msg.type === 'chat');
const joinMessages = messages.filter(msg => msg.type === 'join');

console.log(`Chat: ${chatMessages.length}, Joins: ${joinMessages.length}`);
```