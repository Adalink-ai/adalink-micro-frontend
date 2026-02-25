# 🤖 Regras para IA

> **Regras obrigatórias que a IA deve seguir ao gerar código para micro-frontends Adalink**

## 📋 Estrutura de Arquivos

### Micro-Frontend Completo

```
chat-module/
├── src/
│   ├── components/           # Componentes React
│   │   ├── ui/              # Componentes de UI (Button, Input, etc.)
│   │   ├── features/        # Componentes de feature (ChatList, MessageBubble)
│   │   └── pages/           # Páginas/Views (ChatPage, SettingsPage)
│   │
│   ├── hooks/               # Custom hooks
│   │   ├── useChat.ts
│   │   └── useMessages.ts
│   │
│   ├── stores/              # Zustand stores
│   │   └── chatStore.ts
│   │
│   ├── services/            # API calls
│   │   └── chatApi.ts
│   │
│   ├── types/               # TypeScript types
│   │   └── index.ts
│   │
│   ├── utils/               # Utilitários
│   │   └── formatters.ts
│   │
│   ├── styles/              # Estilos globais do MF
│   │   └── index.css
│   │
│   ├── App.tsx              # Entry point do MF
│   ├── bootstrap.tsx        # Inicialização
│   └── index.ts             # Module Federation exports
│
├── public/                  # Assets estáticos
├── webpack.config.js        # Config MF
├── package.json
├── tsconfig.json
└── README.md
```

### Componente React

```typescript
// src/components/features/MessageBubble/MessageBubble.tsx
import React from 'react'
import { cn } from '@adalink/mf-core'
import { Avatar } from '@adalink/ui'
import type { Message } from '@/types'

interface MessageBubbleProps {
  message: Message
  isOwn: boolean
  className?: string
}

/**
 * Componente que renderiza uma mensagem no chat
 * 
 * @example
 * <MessageBubble message={msg} isOwn={true} />
 */
export function MessageBubble({ message, isOwn, className }: MessageBubbleProps) {
  return (
    <div
      className={cn(
        'flex gap-3 p-4',
        isOwn ? 'flex-row-reverse' : 'flex-row',
        className
      )}
      data-testid="message-bubble"
    >
      <Avatar src={message.author.avatar} name={message.author.name} />
      
      <div
        className={cn(
          'max-w-[70%] rounded-lg p-3',
          isOwn ? 'bg-blue-500 text-white' : 'bg-gray-100'
        )}
      >
        <p className="text-sm">{message.content}</p>
        <time className="text-xs opacity-70">
          {formatTime(message.timestamp)}
        </time>
      </div>
    </div>
  )
}
```

## 🎨 Regras de Componentes

### 1. Componentes Funcionais Obrigatórios

```typescript
// ✅ CORRETO
function UserCard({ user }: UserCardProps) {
  return <div>{user.name}</div>
}

// ❌ ERRADO - NÃO usar classes
class UserCard extends React.Component {
  render() {
    return <div>{this.props.user.name}</div>
  }
}
```

### 2. Props Interface Sempre Tipada

```typescript
// ✅ CORRETO
interface ButtonProps {
  children: React.ReactNode
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  onClick?: () => void
  className?: string
}

export function Button({ 
  children, 
  variant = 'primary',
  size = 'md',
  disabled = false,
  onClick,
  className 
}: ButtonProps) {
  // ...
}
```

### 3. Composição sobre Configuração

```typescript
// ✅ CORRETO - Composição
<Card>
  <CardHeader>
    <CardTitle>Título</CardTitle>
  </CardHeader>
  <CardContent>Conteúdo</CardContent>
</Card>

// ❌ ERRADO - Muitas props
<Card
  title="Título"
  content="Conteúdo"
  showHeader={true}
  headerVariant="default"
/>
```

## 🔄 Regras de Hooks

### 1. Hooks Sempre no Topo

```typescript
// ✅ CORRETO
function Component() {
  const [count, setCount] = useState(0)
  const user = useUser()
  const router = useRouter()
  
  if (!user) return null
  
  return <div>{count}</div>
}

// ❌ ERRADO - Hook após early return
function Component() {
  const [count, setCount] = useState(0)
  
  if (!user) return null // ❌
  
  const router = useRouter() // Hook após return
  
  return <div>{count}</div>
}
```

### 2. Custom Hooks para Lógica Reutilizável

```typescript
// ✅ CORRETO
function useChatMessages(chatId: string) {
  const [messages, setMessages] = useState<Message[]>([])
  const [loading, setLoading] = useState(false)
  
  useEffect(() => {
    setLoading(true)
    fetchMessages(chatId)
      .then(setMessages)
      .finally(() => setLoading(false))
  }, [chatId])
  
  const sendMessage = useCallback(async (content: string) => {
    const newMessage = await api.sendMessage(chatId, content)
    setMessages(prev => [...prev, newMessage])
  }, [chatId])
  
  return { messages, loading, sendMessage }
}

// Uso
function ChatPage({ chatId }: { chatId: string }) {
  const { messages, loading, sendMessage } = useChatMessages(chatId)
  // ...
}
```

### 3. useEffect com Cleanup

```typescript
// ✅ CORRETO
useEffect(() => {
  const subscription = api.subscribeToMessages(chatId, (msg) => {
    setMessages(prev => [...prev, msg])
  })
  
  // Cleanup obrigatório
  return () => {
    subscription.unsubscribe()
  }
}, [chatId])
```

## 🏪 Regras de State Management

### 1. Zustand para Estado Global

```typescript
// stores/userStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface UserState {
  user: User | null
  isLoading: boolean
  setUser: (user: User | null) => void
  logout: () => void
}

export const useUserStore = create<UserState>()(
  persist(
    (set) => ({
      user: null,
      isLoading: false,
      setUser: (user) => set({ user }),
      logout: () => set({ user: null }),
    }),
    {
      name: 'user-storage',
    }
  )
)
```

### 2. Estado Local vs Global

```typescript
// ✅ Estado LOCAL - useState
function FormComponent() {
  const [formData, setFormData] = useState({}) // Só esse componente usa
  
  return <form>...</form>
}

// ✅ Estado GLOBAL - Zustand
// Dados que precisam ser acessados por múltiplos componentes
const { user } = useUserStore() // Usado em Header, Profile, Settings
```

## 🎭 Regras de Styling

### 1. Tailwind CSS Obrigatório

```typescript
// ✅ CORRETO - Tailwind
<button className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600">
  Click
</button>

// ❌ ERRADO - CSS modules, styled-components, etc.
<button className={styles.button}>Click</button>
```

### 2. cn() para Classes Condicionais

```typescript
import { cn } from '@adalink/mf-core'

// ✅ CORRETO
<div className={cn(
  'base-classes',
  isActive && 'active-class',
  size === 'lg' ? 'text-lg' : 'text-sm',
  className // Sempre aceitar className prop
)}>
```

### 3. Isolamento CSS

```typescript
// ✅ Sempre usar prefixo do MF
// chat-module/src/App.tsx
export default function ChatApp() {
  return (
    <div className="chat-module">
      {/* Todo conteúdo dentro de .chat-module */}
    </div>
  )
}

// chat-module/src/styles/index.css
.chat-module {
  /* Estilos isolados */
}

.chat-module .message-bubble {
  /* Componente específico */
}
```

## 📡 Regras de Module Federation

### 1. Configuração Padrão

```javascript
// webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'chatModule',
      filename: 'remoteEntry.js',
      exposes: {
        './ChatApp': './src/App',
        './ChatPage': './src/pages/ChatPage',
        './hooks': './src/hooks',
      },
      shared: {
        react: { singleton: true, requiredVersion: '^18.0.0' },
        'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
        'react-router-dom': { singleton: true },
        '@adalink/ui': { singleton: true },
        zustand: { singleton: true },
      },
    }),
  ],
}
```

### 2. Lazy Loading de MFs

```typescript
// Shell - Carregamento dinâmico
import { lazy, Suspense } from 'react'
import { ErrorBoundary } from '@adalink/ui'

const ChatApp = lazy(() => import('chatModule/ChatApp'))

function MicroFrontendLoader() {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      <Suspense fallback={<LoadingSpinner />}>
        <ChatApp />
      </Suspense>
    </ErrorBoundary>
  )
}
```

## 🧪 Regras de Testes

### 1. Estrutura de Testes

```typescript
// Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
  
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click</Button>)
    
    fireEvent.click(screen.getByText('Click'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
  
  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Disabled</Button>)
    expect(screen.getByText('Disabled')).toBeDisabled()
  })
})
```

### 2. Test IDs

```typescript
// ✅ Usar data-testid para testes
<button data-testid="submit-button">

// Nos testes
screen.getByTestId('submit-button')
```

## 🚫 Anti-Patterns (NUNCA FAZER)

### 1. Nunca usar var/let quando const é possível

```typescript
// ❌ ERRADO
let name = 'John'

// ✅ CORRETO
const name = 'John'
```

### 2. Nunca usar any

```typescript
// ❌ ERRADO
function processData(data: any) { }

// ✅ CORRETO
interface Data {
  id: string
  value: number
}
function processData(data: Data) { }
```

### 3. Nunca usar console.log em produção

```typescript
// ❌ ERRADO
console.log('Debug:', data)

// ✅ CORRETO - Usar logger
import { logger } from '@adalink/mf-core'
logger.debug('Debug:', data)
```

### 4. Nunca importar de barrel files internos

```typescript
// ❌ ERRADO
import { Button } from '@/components'

// ✅ CORRETO
import { Button } from '@/components/ui/Button'
```

### 5. Nunca usar indexes como keys em listas dinâmicas

```typescript
// ❌ ERRADO
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}

// ✅ CORRETO
{items.map((item) => (
  <div key={item.id}>{item.name}</div>
))}
```

## 📝 Formatação e Estilo

### 1. Prettier Config

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "arrowParens": "avoid"
}
```

### 2. ESLint Config

```javascript
// .eslintrc.js
module.exports = {
  extends: [
    '@adalink/eslint-config/react',
    '@adalink/eslint-config/typescript',
    '@adalink/eslint-config/micro-frontend',
  ],
  rules: {
    // Regras específicas
    '@adalink/no-console-log': 'error',
    '@adalink/require-data-testid': 'warn',
  },
}
```

## 🔍 Prompts para IA

Quando pedir para a IA gerar código, use estes prompts:

### Gerar Componente
```
/ai create-component --name UserCard --type feature --props "user: User, onEdit: () => void"

Contexto:
- MF: user-management
- Deve usar Tailwind
- Props tipadas
- Suportar dark mode
- Acessível (ARIA)
```

### Gerar Hook
```
/ai create-hook --name useUserSearch --params "query: string"

Requisitos:
- Usar Zustand para cache
- Debounce de 300ms
- Cancelar requisições anteriores
- Tratar erros
```

### Gerar Micro-Frontend
```
/ai create-micro-frontend --name notification-center --routes "/notifications/*"

Features:
- Lista de notificações
- Marcar como lida
- Configurações
- Exportar hooks para outros MFs
```

## 📚 Recursos Adicionais

- [React Patterns](./patterns/react.md)
- [TypeScript Guidelines](./patterns/typescript.md)
- [Module Federation](./patterns/module-federation.md)
- [Testing Best Practices](./patterns/testing.md)
