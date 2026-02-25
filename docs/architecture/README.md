# 🏛️ Arquitetura Micro-Frontend

## Visão Geral

Adalink utiliza uma arquitetura de micro-frontends baseada em **Module Federation** para permitir:

- Desenvolvimento independente de módulos
- Deploys separados sem downtime
- Escalabilidade de equipes
- Tecnologias heterogêneas (quando necessário)

## Arquitetura de Alto Nível

```mermaid
graph TB
    subgraph "Browser"
        subgraph "Shell Application (Host)"
            SHELL[Shell Container]
            ROUTER[Router Unificado]
            AUTH[Auth Context]
            STORE[State Global]
            UI[Design System]
        end
        
        subgraph "Micro-Frontend 1"
            MF1_APP[Chat App]
            MF1_ROUTES[/chat/*]
        end
        
        subgraph "Micro-Frontend 2"
            MF2_APP[Dashboard App]
            MF2_ROUTES[/dashboard/*]
        end
        
        subgraph "Micro-Frontend 3"
            MF3_APP[Settings App]
            MF3_ROUTES[/settings/*]
        end
    end
    
    subgraph "Infrastructure"
        CDN[CDN Assets]
        API[API Gateway]
    end
    
    SHELL -->|carrega| MF1_APP
    SHELL -->|carrega| MF2_APP
    SHELL -->|carrega| MF3_APP
    
    MF1_APP -->|consome| API
    MF2_APP -->|consome| API
    MF3_APP -->|consome| API
    
    CDN -->|serve| SHELL
    CDN -->|serve| MF1_APP
    CDN -->|serve| MF2_APP
    CDN -->|serve| MF3_APP
```

## Componentes da Arquitetura

### 1. Shell Application (Host)

**Responsabilidades:**
- Orquestração de micro-frontends
- Roteamento unificado
- Autenticação/Autorização global
- Design system base
- State management compartilhado

**NÃO deve conter:**
- Lógica de negócio específica
- Componentes de domínio
- Estado de micro-frontend

### 2. Micro-Frontends (Remotes)

**Características:**
- Aplicações independentes
- Roteamento próprio (prefixado)
- Estado isolado
- Deploy independente
- Build separado

**Exemplos:**
- `/chat` - Chat e mensagens
- `/dashboard` - Analytics e métricas
- `/settings` - Configurações de conta
- `/agents` - Gerenciamento de agentes

### 3. Shared Dependencies

**Sempre compartilhadas:**
- React
- React DOM
- React Router
- Design System (@adalink/ui)
- Utilitários comuns

**NUNCA compartilhadas:**
- Estado específico de MF
- Lógica de negócio
- Componentes de domínio

## Fluxo de Carregamento

```
1. Usuário acessa https://app.adalink.ai/chat
   ↓
2. Shell carrega (HTML + CSS + JS)
   ↓
3. Router identifica rota /chat
   ↓
4. Shell consulta registry de MFs
   ↓
5. Carrega remoteEntry.js do Chat MF
   ↓
6. Module Federation resolve dependências
   ↓
7. Renderiza ChatApp no container
   ↓
8. ChatApp funciona de forma isolada
```

## Decisões Arquiteturais

### 1. Por que Module Federation?

**Vantagens:**
- Runtime integration (não build-time)
- Shared dependencies automáticas
- Fallbacks e retries nativos
- Suporte oficial Webpack/Rspack

**Alternativas consideradas:**
- **iframe**: Isolamento excessivo, difícil comunicação
- **Web Components**: Boa opção, mas menos maduro no ecossistema React
- **Build-time integration**: Perde independência de deploy

### 2. Por que React em todos os MFs?

**Decisão:** Manter React como padrão para:
- Compartilhamento eficiente de dependências
- Consistência de desenvolvimento
- Reutilização de componentes
- Facilidade de manutenção

**Quando quebrar essa regra:**
- Migrar legacy systems gradualmente
- Componentes muito específicos (gráficos 3D, etc.)

### 3. Roteamento: Unificado vs Distribuído

**Abordagem escolhida:** Router unificado no Shell

**Por quê:**
- Navegação consistente
- Transições suaves
- Controle centralizado
- Analytics unificado

**Implementação:**
```typescript
// Shell Router
const routes = [
  {
    path: '/chat/*',
    element: <MicroFrontendLoader name="chat" />
  },
  {
    path: '/dashboard/*',
    element: <MicroFrontendLoader name="dashboard" />
  }
]
```

### 4. State Management

**Hierarquia de Estado:**

```
┌─────────────────────────────────────┐
│  Global State (Shell)               │  ← Auth, User, Theme
│  - Zustand                          │
├─────────────────────────────────────┤
│  Cross-MF State (Shared)            │  ← Notificações, Modal global
│  - Event Bus / Zustand              │
├─────────────────────────────────────┤
│  MF State (Isolated)                │  ← Dados específicos do MF
│  - Zustand / Redux / Context        │
├─────────────────────────────────────┤
│  Component State                    │  ← useState, useReducer
│  - React Hooks                      │
└─────────────────────────────────────┘
```

## Padrões de Comunicação

### 1. Props Down (Shell → MF)

```typescript
// Shell passa contexto para MF
<MicroFrontend
  name="chat"
  props={{
    user: currentUser,
    theme: currentTheme,
    onNotification: handleNotification
  }}
/>
```

### 2. Events Up (MF → Shell)

```typescript
// MF emite eventos para Shell
const { emit } = useMicroFrontend()

emit('navigate', { to: '/dashboard' })
emit('notification', { type: 'success', message: 'Mensagem enviada' })
emit('analytics', { event: 'message_sent', data: {...} })
```

### 3. Shared State (Cross-cutting)

```typescript
// Store compartilhada via Zustand
import { useSharedStore } from '@adalink/mf-core'

const useNotificationStore = useSharedStore('notifications')

// MF1 adiciona notificação
const { addNotification } = useNotificationStore()
addNotification({ title: 'Novo alerta' })

// MF2 lê notificações
const { notifications } = useNotificationStore()
```

## Segurança

### Isolamento

1. **CSS Isolation:**
```css
/* Cada MF usa prefixo único */
.chat-module {
  /* styles */
}
```

2. **JavaScript Isolation:**
- Strict mode
- Error boundaries
- Try-catch em comunicação

3. **Autenticação:**
```typescript
// Shell gerencia auth
const { isAuthenticated, user } = useAuth()

// MF recebe token via props
<MicroFrontend
  authToken={user.accessToken}
  permissions={user.permissions}
/>
```

### Validação de Origem

```typescript
// Só carregar MFs de domínios confiáveis
const ALLOWED_ORIGINS = [
  'https://chat.adalink.ai',
  'https://dashboard.adalink.ai',
  // ...
]

if (!ALLOWED_ORIGINS.includes(origin)) {
  throw new Error('Micro-frontend origin not allowed')
}
```

## Performance

### Estratégias

1. **Lazy Loading:**
```typescript
const ChatMF = lazy(() => import('chat/ChatApp'))
```

2. **Preload:**
```typescript
// Pré-carregar MF em hover
const preloadChat = () => {
  const link = document.createElement('link')
  link.rel = 'prefetch'
  link.href = 'https://chat.adalink.ai/remoteEntry.js'
  document.head.appendChild(link)
}
```

3. **Caching:**
- remoteEntry.js: Cache com versionamento
- shared dependencies: Long-term caching
- chunks individuais: Cache por hash

### Métricas

| Métrica | Target | Ação se exceder |
|---------|--------|-----------------|
| Time to First Micro-Frontend | < 2s | Lazy loading, code splitting |
| Bundle Size (MF) | < 500KB | Tree shaking, dynamic imports |
| Shared Dependencies | < 200KB | Analisar duplicação |
| Runtime Performance | 60fps | Otimizar renderização |

## Deploy

### Estratégia

1. **Shell:** Deploy em `app.adalink.ai`
2. **Micro-frontends:** Deploys independentes em subdomínios
3. **Module Federation:** Configurado para apontar para URLs específicas

### Pipeline

```yaml
# Shell deploy
- Build shell
- Deploy to Vercel (app.adalink.ai)

# MF deploy  
- Build MF
- Deploy to Vercel (chat.adalink.ai)
- Update MF registry
- Shell detecta nova versão (runtime)
```

### Rollback

- Shell: Rollback independente
- MF: Rollback não afeta outros MFs
- Shared deps: Versionamento semântico

## Exemplos

Veja exemplos completos em [`/examples`](../examples/):

- [`shell/`](../examples/shell/) - App shell com Module Federation
- [`chat-module/`](../examples/modules/chat/) - Micro-frontend de chat
- [`dashboard-module/`](../examples/modules/dashboard/) - Micro-frontend de dashboard

## Referências

- [Module Federation Documentation](https://module-federation.io/)
- [Webpack Module Federation](https://webpack.js.org/concepts/module-federation/)
- [Micro-Frontends Pattern](https://martinfowler.com/articles/micro-frontends.html)

## ADRs (Architecture Decision Records)

- [ADR-001: Module Federation vs Alternativas](./adr/001-module-federation.md)
- [ADR-002: Roteamento Unificado](./adr/002-routing-approach.md)
- [ADR-003: Estratégia de Estado](./adr/003-state-management.md)
- [ADR-004: CSS Isolation](./adr/004-css-isolation.md)
