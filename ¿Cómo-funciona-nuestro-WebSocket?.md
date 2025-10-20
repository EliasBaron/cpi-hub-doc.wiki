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


### ¿Qué pasa en cada paso?

**1. Conexión inicial:**
- **Chat Component**: Cuando el usuario entra al chat, inicializa el hook
- **useWebSocket Hook**: Establece la conexión WebSocket con el servidor
- **WebSocket Server**: Acepta la conexión y confirma que está abierta
- **Hook**: Notifica al componente que ya está conectado

**2. Envío de mensaje:**
- **Chat Component**: Usuario escribe mensaje y lo envía
- **Backend API**: Recibe el mensaje via HTTP POST
- **WebSocket Server**: Procesa el mensaje y lo distribuye
- **Hook**: Recibe el mensaje y actualiza la lista

**3. Desconexión:**
- **Chat Component**: Usuario sale del chat, componente se desmonta
- **Hook**: Detecta el desmontaje y cierra la conexión WebSocket
- **WebSocket Server**: Confirma que la conexión se cerró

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

