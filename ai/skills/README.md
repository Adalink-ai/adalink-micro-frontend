# 🎓 Skills para IA

> **Capabilities e conhecimentos específicos que a IA deve dominar**

## 🏗️ Micro-Frontend Architecture

### Module Federation

**O que deve saber:**
- Configuração de Module Federation no Webpack/Rspack
- Shared dependencies singleton
- Exposição e consumo de módulos
- Lazy loading de micro-frontends
- Error boundaries em MFs

**Padrões:**
```typescript
// ✅ Configuração correta
const config = {
  name: 'chatModule',
  filename: 'remoteEntry.js',
  exposes: {
    './ChatApp': './src/App',
    './hooks': './src/hooks',
  },
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
}
```

### Shell vs Micro-Frontend

**Shell (Host):**
- Orquestração de MFs
- Roteamento unificado
- State global
- Design system base

**Micro-Frontend (Remote):**
- Aplicação independente
- Estado isolado
- Deploy separado
- Domínio específico

## ⚛️ React Advanced

### Hooks Avançados

**useCallback:**
```typescript
// ✅ Use para callbacks passados a componentes filhos
const handleSubmit = useCallback((data: FormData) => {
  submitForm(data)
}, [submitForm])

// ✅ Use para callbacks em useEffect
useEffect(() => {
  const handler = () => handleResize()
  window.addEventListener('resize', handler)
  return () => window.removeEventListener('resize', handler)
}, [handleResize])
```

**useMemo:**
```typescript
// ✅ Use para cálculos caros
const filteredData = useMemo(() => {
  return data.filter(item => item.active)
}, [data])

// ✅ Use para objetos estáveis
const config = useMemo(() => ({
  apiUrl: '/api',
  timeout: 5000,
}), [])
```

**Custom Hooks:**
```typescript
// ✅ Hook bem estruturado
function useAsyncOperation<T>(operation: () => Promise<T>) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)
  
  const execute = useCallback(async () => {
    setLoading(true)
    setError(null)
    try {
      const result = await operation()
      setData(result)
      return result
    } catch (err) {
      setError(err as Error)
      throw err
    } finally {
      setLoading(false)
    }
  }, [operation])
  
  return { data, loading, error, execute }
}
```

### Performance

**Memoização de Componentes:**
```typescript
// ✅ Componente memoizado
interface ListProps {
  items: Item[]
  onItemClick: (id: string) => void
}

export const ItemList = memo(function ItemList({ items, onItemClick }: ListProps) {
  return (
    <ul>
      {items.map(item => (
        <Item key={item.id} item={item} onClick={onItemClick} />
      ))}
    </ul>
  )
})

// ✅ Props estáveis no pai
function Parent() {
  const [items, setItems] = useState<Item[]>([])
  
  // Callback memoizado
  const handleItemClick = useCallback((id: string) => {
    console.log('Clicked:', id)
  }, [])
  
  return <ItemList items={items} onItemClick={handleItemClick} />
}
```

**Virtualização:**
```typescript
// ✅ Listas grandes virtualizadas
import { FixedSizeList as List } from 'react-window'

function VirtualizedList({ items }: { items: Item[] }) {
  const Row = ({ index, style }: { index: number; style: React.CSSProperties }) => (
    <div style={style}>
      {items[index].name}
    </div>
  )
  
  return (
    <List
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {Row}
    </List>
  )
}
```

## 🏪 State Management

### Zustand

**Store Básico:**
```typescript
import { create } from 'zustand'
import { devtools, persist } from 'zustand/middleware'

interface UserStore {
  user: User | null
  setUser: (user: User | null) => void
  logout: () => void
}

export const useUserStore = create<UserStore>()(
  devtools(
    persist(
      (set) => ({
        user: null,
        setUser: (user) => set({ user }),
        logout: () => set({ user: null }),
      }),
      {
        name: 'user-storage',
      }
    ),
    { name: 'UserStore' }
  )
)
```

**Store com Ações Complexas:**
```typescript
interface ChatStore {
  messages: Message[]
  loading: boolean
  error: string | null
  
  // Ações
  addMessage: (message: Message) => void
  sendMessage: (content: string) => Promise<void>
  deleteMessage: (id: string) => void
  clearChat: () => void
}

export const useChatStore = create<ChatStore>()((set, get) => ({
  messages: [],
  loading: false,
  error: null,
  
  addMessage: (message) => {
    set((state) => ({
      messages: [...state.messages, message],
    }))
  },
  
  sendMessage: async (content) => {
    set({ loading: true, error: null })
    try {
      const response = await api.sendMessage(content)
      get().addMessage(response)
    } catch (err) {
      set({ error: (err as Error).message })
    } finally {
      set({ loading: false })
    }
  },
  
  deleteMessage: (id) => {
    set((state) => ({
      messages: state.messages.filter(m => m.id !== id),
    }))
  },
  
  clearChat: () => set({ messages: [], error: null }),
}))
```

**Selectors Otimizados:**
```typescript
// ✅ Selector específico (não recria função)
const useMessageCount = () => {
  return useChatStore(useCallback(state => state.messages.length, []))
}

// ✅ Shallow comparison para objetos
const useChatInfo = () => {
  return useChatStore(
    useCallback(
      state => ({
        count: state.messages.length,
        loading: state.loading,
      }),
      []
    ),
    shallow // Comparação rasa
  )
}
```

## 🎨 Tailwind CSS

### Padrões de Design

**Componentes com Variantes:**
```typescript
import { cva, type VariantProps } from 'class-variance-authority'

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md font-medium transition-colors',
  {
    variants: {
      variant: {
        default: 'bg-blue-500 text-white hover:bg-blue-600',
        secondary: 'bg-gray-200 text-gray-900 hover:bg-gray-300',
        danger: 'bg-red-500 text-white hover:bg-red-600',
        ghost: 'hover:bg-gray-100',
      },
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4 text-base',
        lg: 'h-12 px-6 text-lg',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'md',
    },
  }
)

interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export function Button({ className, variant, size, ...props }: ButtonProps) {
  return (
    <button
      className={cn(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```

**Layout Responsivo:**
```typescript
// ✅ Mobile-first
<div className="
  grid
  grid-cols-1          // Mobile: 1 coluna
  md:grid-cols-2       // Tablet: 2 colunas
  lg:grid-cols-3       // Desktop: 3 colunas
  xl:grid-cols-4       // Large: 4 colunas
  gap-4
  p-4
  md:p-6
  lg:p-8
">
```

**Dark Mode:**
```typescript
// ✅ Suporte a dark mode
<div className="
  bg-white dark:bg-gray-900
  text-gray-900 dark:text-gray-100
  border border-gray-200 dark:border-gray-700
">
```

## 🧪 Testing

### React Testing Library

**Teste de Componente:**
```typescript
import { render, screen, fireEvent, waitFor } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ChatInput } from './ChatInput'

describe('ChatInput', () => {
  it('renders input field', () => {
    render(<ChatInput onSend={jest.fn()} />)
    expect(screen.getByPlaceholderText('Digite sua mensagem...')).toBeInTheDocument()
  })
  
  it('calls onSend when form is submitted', async () => {
    const user = userEvent.setup()
    const onSend = jest.fn()
    
    render(<ChatInput onSend={onSend} />)
    
    const input = screen.getByPlaceholderText('Digite sua mensagem...')
    await user.type(input, 'Hello')
    await user.click(screen.getByRole('button', { name: /enviar/i }))
    
    expect(onSend).toHaveBeenCalledWith('Hello')
  })
  
  it('clears input after sending', async () => {
    const user = userEvent.setup()
    
    render(<ChatInput onSend={jest.fn()} />)
    
    const input = screen.getByPlaceholderText('Digite sua mensagem...')
    await user.type(input, 'Hello')
    await user.click(screen.getByRole('button', { name: /enviar/i }))
    
    expect(input).toHaveValue('')
  })
  
  it('does not submit empty messages', async () => {
    const user = userEvent.setup()
    const onSend = jest.fn()
    
    render(<ChatInput onSend={onSend} />)
    
    await user.click(screen.getByRole('button', { name: /enviar/i }))
    
    expect(onSend).not.toHaveBeenCalled()
  })
  
  it('shows loading state', () => {
    render(<ChatInput onSend={jest.fn()} isLoading />)
    
    expect(screen.getByRole('button')).toBeDisabled()
    expect(screen.getByText(/enviando/i)).toBeInTheDocument()
  })
})
```

**Teste de Hook:**
```typescript
import { renderHook, act } from '@testing-library/react'
import { useCounter } from './useCounter'

describe('useCounter', () => {
  it('initializes with default value', () => {
    const { result } = renderHook(() => useCounter())
    expect(result.current.count).toBe(0)
  })
  
  it('initializes with provided value', () => {
    const { result } = renderHook(() => useCounter(10))
    expect(result.current.count).toBe(10)
  })
  
  it('increments count', () => {
    const { result } = renderHook(() => useCounter())
    
    act(() => {
      result.current.increment()
    })
    
    expect(result.current.count).toBe(1)
  })
  
  it('decrements count', () => {
    const { result } = renderHook(() => useCounter(5))
    
    act(() => {
      result.current.decrement()
    })
    
    expect(result.current.count).toBe(4)
  })
})
```

## 🔒 Security

### Prevenção de XSS

```typescript
// ✅ Sanitizar HTML
import DOMPurify from 'dompurify'

function RichText({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html)
  return <div dangerouslySetInnerHTML={{ __html: clean }} />
}

// ✅ Escape automático (React)
function UserContent({ text }: { text: string }) {
  // React escapa automaticamente
  return <div>{text}</div> // Safe
}

// ❌ NUNCA renderizar sem sanitização
function Unsafe({ html }: { html: string }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} /> // XSS!
}
```

### Validação de Input

```typescript
import { z } from 'zod'

const UserSchema = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
  age: z.number().min(0).max(150).optional(),
})

type User = z.infer<typeof UserSchema>

function createUser(data: unknown): User {
  return UserSchema.parse(data) // Valida e tipa
}
```

## 🚀 Performance

### Lazy Loading

```typescript
// ✅ Componentes pesados lazy-loaded
const HeavyChart = lazy(() => import('./HeavyChart'))

function Dashboard() {
  return (
    <Suspense fallback={<ChartSkeleton />}>
      <HeavyChart data={data} />
    </Suspense>
  )
}
```

### Code Splitting

```typescript
// ✅ Rotas code-splitted
import { lazy } from 'react'
import { Route, Routes } from 'react-router-dom'

const ChatPage = lazy(() => import('./pages/ChatPage'))
const SettingsPage = lazy(() => import('./pages/SettingsPage'))

function App() {
  return (
    <Routes>
      <Route path="/chat/*" element={<ChatPage />} />
      <Route path="/settings/*" element={<SettingsPage />} />
    </Routes>
  )
}
```

### Otimização de Imagens

```typescript
// ✅ Next.js Image
import Image from 'next/image'

<Image
  src="/photo.jpg"
  alt="Photo"
  width={800}
  height={600}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,..."
/>

// ✅ Lazy loading nativo
<img
  src="photo.jpg"
  loading="lazy"
  alt="Photo"
/>
```

## 📚 Recursos de Aprendizado

- [React Patterns](https://reactpatterns.com/)
- [Testing Library](https://testing-library.com/docs/)
- [Zustand Docs](https://docs.pmnd.rs/zustand/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Module Federation](https://module-federation.io/)
