# 🏗️ Adalink Micro-Frontend Architecture

> **Sistema de arquitetura micro-frontend para IA-driven development e code review automatizado**

## 📋 Visão Geral

Este repositório define a arquitetura, padrões e guidelines para desenvolvimento de micro-frontends na plataforma Adalink, com foco em:

- 🤖 **IA-First Development**: Regras e skills para IA gerar código de qualidade
- 🔍 **Code Review Automatizado**: Templates e checklists para review por IA
- 🏗️ **Micro-Frontend Architecture**: Padrões de composição e isolamento
- 📚 **Documentação Viva**: Especificações técnicas detalhadas

## 🎯 Objetivos

1. **Padronizar** desenvolvimento de micro-frontends
2. **Acelerar** desenvolvimento com IA (GitHub Copilot, Claude, etc.)
3. **Garantir** qualidade via code review automatizado
4. **Documentar** decisões arquiteturais e padrões

## 📁 Estrutura do Repositório

```
adalink-micro-frontend/
├── 📖 docs/                          # Documentação principal
│   ├── architecture/                 # Arquitetura e decisões
│   ├── patterns/                     # Padrões de design
│   ├── standards/                    # Padrões de código
│   └── examples/                     # Exemplos práticos
│
├── 🤖 ai/                            # Configurações para IA
│   ├── rules/                        # Regras de código
│   ├── skills/                       # Skills e capabilities
│   ├── commands/                     # Comandos específicos
│   └── templates/                    # Templates para IA
│
├── 🔍 code-review/                   # Code review automatizado
│   ├── checklists/                   # Checklists por tipo
│   ├── templates/                    # Templates de review
│   └── automation/                   # Scripts de automação
│
├── 🏗️ packages/                      # Packages compartilhados
│   ├── core/                         # Core do sistema
│   ├── ui/                           # Design system
│   └── utils/                        # Utilitários
│
├── 📦 apps/                          # Aplicações exemplo
│   ├── shell/                        # App shell (host)
│   └── modules/                      # Micro-frontends exemplo
│
└── 🛠️ tools/                         # Ferramentas e scripts
    ├── generators/                   # Geradores de código
    └── linting/                      # Configs de lint
```

## 🚀 Quick Start

### Para Desenvolvedores

1. **Leia a documentação de arquitetura**: [`docs/architecture/README.md`](docs/architecture/README.md)
2. **Entenda os padrões**: [`docs/patterns/README.md`](docs/patterns/README.md)
3. **Configure seu ambiente**: [`docs/getting-started.md`](docs/getting-started.md)

### Para IA (Copilot, Claude, etc.)

1. **Carregue as regras**: [`ai/rules/`](ai/rules/)
2. **Use os templates**: [`ai/templates/`](ai/templates/)
3. **Siga os comandos**: [`ai/commands/`](ai/commands/)

## 🏛️ Arquitetura

### Micro-Frontend Pattern: Module Federation

```mermaid
graph TB
    subgraph "Shell App (Host)"
        S[Shell Container]
        R[Router]
        SM[State Management]
    end
    
    subgraph "Micro-Frontends (Remotes)"
        MF1[Chat Module]
        MF2[Dashboard Module]
        MF3[Settings Module]
    end
    
    subgraph "Shared Dependencies"
        SD[Design System]
        SU[Utils]
        ST[Types]
    end
    
    S -->|carrega| MF1
    S -->|carrega| MF2
    S -->|carrega| MF3
    
    MF1 -.->|usa| SD
    MF2 -.->|usa| SD
    MF3 -.->|usa| SD
```

### Princípios Fundamentais

1. **Independência**: Cada MF pode ser desenvolvido, testado e deployado isoladamente
2. **Isolamento**: Escopo CSS e JavaScript isolados
3. **Composição**: Shell orquestra múltiplos MFs
4. **Shared Dependencies**: Bibliotecas compartilhadas via Module Federation

## 🤖 IA-Driven Development

### Regras para IA

As regras definem como a IA deve gerar código:

- **Estrutura**: Como organizar arquivos e pastas
- **Nomenclatura**: Convenções de naming
- **Padrões**: Design patterns obrigatórios
- **Anti-patterns**: O que NÃO fazer

Veja: [`ai/rules/`](ai/rules/)

### Skills

Capabilities específicas que a IA deve dominar:

- **React + TypeScript**: Melhores práticas
- **Module Federation**: Configuração e uso
- **State Management**: Zustand, Redux, Context
- **Styling**: Tailwind, CSS Modules, Styled Components

Veja: [`ai/skills/`](ai/skills/)

### Comandos

Comandos específicos para interação com IA:

```bash
# Gerar novo micro-frontend
/ai generate micro-frontend --name chat-module

# Analisar código
/ai review --scope performance --file src/components/Chat.tsx

# Criar componente seguindo design system
/ai create-component --type button --variant primary
```

Veja: [`ai/commands/`](ai/commands/)

## 🔍 Code Review Automatizado

### Checklists por Tipo

Cada tipo de mudança tem seu checklist:

- **Componente React**: Props, estado, efeitos, performance
- **API Route**: Validação, segurança, tratamento de erro
- **Micro-Frontend**: Module Federation, lazy loading, isolamento

Veja: [`code-review/checklists/`](code-review/checklists/)

### Template de Review

```markdown
## Code Review: [Nome da Feature]

### ✅ Checklist Arquitetura
- [ ] Segue padrão de micro-frontend
- [ ] Isolamento CSS/JavaScript correto
- [ ] Shared dependencies configuradas

### ✅ Checklist Código
- [ ] TypeScript estritamente tipado
- [ ] Componentes funcionais com hooks
- [ ] Tratamento de erros implementado

### ✅ Checklist Performance
- [ ] Lazy loading aplicado
- [ ] Memoização onde necessário
- [ ] Bundle size analisado

### 📝 Sugestões
...
```

Veja: [`code-review/templates/`](code-review/templates/)

## 📚 Documentação

### Guias Principais

| Guia | Descrição | Link |
|------|-----------|------|
| Arquitetura | Visão geral da arquitetura | [`docs/architecture/README.md`](docs/architecture/README.md) |
| Padrões | Design patterns e boas práticas | [`docs/patterns/README.md`](docs/patterns/README.md) |
| Padrões de Código | Linting, formatação, estilo | [`docs/standards/README.md`](docs/standards/README.md) |
| Primeiros Passos | Setup do ambiente | [`docs/getting-started.md`](docs/getting-started.md) |
| Exemplos | Código de exemplo | [`docs/examples/`](docs/examples/) |

### Decisões Arquiteturais (ADRs)

Documentamos decisões importantes em [`docs/architecture/adr/`](docs/architecture/adr/):

- Por que Module Federation?
- Por que React + TypeScript?
- Estratégia de estado global vs local
- Abordagem de styling

## 🛠️ Ferramentas

### Geradores

```bash
# Gerar micro-frontend completo
npx @adalink/mf-generator create chat-module

# Gerar componente
npx @adalink/mf-generator component Button

# Gerar API route
npx @adalink/mf-generator api-route /api/chat/messages
```

### Linting

```bash
# Análise completa
npm run lint:full

# Análise de micro-frontend
npm run lint:mf

# Análise de performance
npm run lint:perf
```

## 📦 Packages

### Core (`@adalink/mf-core`)

Utilitários fundamentais para micro-frontends:

```typescript
import { registerMicroFrontend, loadRemote } from '@adalink/mf-core'

// Registrar MF
registerMicroFrontend({
  name: 'chat-module',
  entry: 'https://chat.adalink.ai/remoteEntry.js',
  routes: ['/chat']
})

// Carregar dinamicamente
const ChatModule = await loadRemote('chat-module/ChatPage')
```

### UI (`@adalink/mf-ui`)

Design system compartilhado:

```typescript
import { Button, Card, Input } from '@adalink/mf-ui'

<Button variant="primary" size="lg">
  Enviar mensagem
</Button>
```

## 🔄 Integração CI/CD

### Pipeline de Code Review por IA

```yaml
# .github/workflows/ai-code-review.yml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: AI Code Review
        uses: adalink/ai-code-review@v1
        with:
          rules-path: './ai/rules'
          checklists-path: './code-review/checklists'
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## 🤝 Contribuição

1. Leia [`CONTRIBUTING.md`](CONTRIBUTING.md)
2. Siga os padrões definidos em [`docs/standards/`](docs/standards/)
3. Execute code review automatizado antes de abrir PR
4. Documente decisões arquiteturais se necessário

## 📄 Licença

Proprietário - Adalink AI

## 🔗 Links

- [Documentação Completa](https://docs.adalink.ai/micro-frontend)
- [Exemplos de Código](./examples/)
- [Issues e Roadmap](../../issues)

---

**⚠️ Importante**: Este repositório contém regras e guidelines críticos para manter a qualidade e consistência do ecossistema Adalink. Sempre consulte antes de desenvolver novos micro-frontends.
