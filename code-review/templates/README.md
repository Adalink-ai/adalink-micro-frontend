# 🔍 Templates de Code Review

> **Templates estruturados para code review automatizado e manual**

## 📋 Template Principal

```markdown
## 🔍 Code Review: [Título da Feature/Fix]

**Autor:** @autor  
**Revisor:** @revisor  
**Branch:** `feature/nome-da-branch` → `main`  
**Tamanho:** [XS/S/M/L/XL]

---

## ✅ Checklist de Arquitetura

### Micro-Frontend
- [ ] Segue padrão de estrutura de arquivos
- [ ] Module Federation configurado corretamente
- [ ] Shared dependencies definidas
- [ ] Isolamento CSS implementado
- [ ] Não quebra outros MFs
- [ ] Lazy loading aplicado

### Componentes
- [ ] Componente funcional (não classe)
- [ ] Props interface tipada
- [ ] JSDoc/comentários onde necessário
- [ ] Composição sobre configuração
- [ ] Reutilizável quando aplicável

### Estado
- [ ] Estado local vs global bem definido
- [ ] Zustand para estado global
- [ ] useState/useReducer para local
- [ ] Não prop drilling excessivo
- [ ] Cache implementado onde necessário

### Performance
- [ ] Memoização onde necessário (useMemo, useCallback, React.memo)
- [ ] Lazy loading de componentes pesados
- [ ] Imagens otimizadas
- [ ] Bundle size considerado
- [ ] Não re-renders desnecessários

---

## ✅ Checklist de Código

### TypeScript
- [ ] Tipos explícitos (não inferidos implicitamente)
- [ ] Nenhum `any` (salvo exceções documentadas)
- [ ] Interfaces bem definidas
- [ ] Enums em vez de strings mágicas
- [ ] Generic types onde apropriado

### React
- [ ] Hooks no topo do componente
- [ ] useEffect com cleanup quando necessário
- [ ] Custom hooks para lógica reutilizável
- [ ] Error boundaries onde necessário
- [ ] Keys únicas em listas

### Styling
- [ ] Tailwind CSS usado
- [ ] Classes condicionais com `cn()`
- [ ] Design system seguido
- [ ] Responsivo (mobile-first)
- [ ] Dark mode suportado (se aplicável)

### Acessibilidade
- [ ] Atributos ARIA onde necessário
- [ ] Contraste de cores adequado
- [ ] Navegação por teclado
- [ ] Screen reader friendly
- [ ] Focus visible

---

## ✅ Checklist de Testes

- [ ] Testes unitários para componentes
- [ ] Testes de integração para features
- [ ] Mock de APIs/external services
- [ ] Cobertura mínima 80%
- [ ] Testes de snapshot (se apropriado)
- [ ] Testes de acessibilidade

---

## ✅ Checklist de Segurança

- [ ] Não expõe secrets no código
- [ ] Validação de inputs
- [ ] Sanitização de dados
- [ ] Proteção contra XSS
- [ ] Autenticação/Autorização verificada

---

## 📝 Observações

### 👍 Pontos Positivos
- 
- 

### ⚠️ Pontos de Atenção
- 
- 

### ❌ Problemas Críticos
- 

### 💡 Sugestões de Melhoria
1. 
2. 

---

## 🏁 Veredito

- [ ] **Aprovado** - Pode fazer merge
- [ ] **Aprovado com ressalvas** - Pequenos ajustes e pode merge
- [ ] **Solicitado alterações** - Precisa de mudanças significativas
- [ ] **Bloqueado** - Não fazer merge, requer discussão

**Comentários finais:**

```

---

## 📂 Templates Específicos por Tipo

### 🆕 Novo Micro-Frontend

```markdown
## Review: Novo Micro-Frontend [nome]

### Arquitetura
- [ ] Estrutura de pastas correta
- [ ] webpack.config.js configurado
- [ ] Module Federation expositions definidas
- [ ] Shared dependencies configuradas
- [ ] package.json com scripts padrão

### Integração
- [ ] Rota registrada no Shell
- [ ] Lazy loading implementado
- [ ] Error boundary configurado
- [ ] Loading states definidos

### Documentação
- [ ] README.md criado
- [ ] Exemplo de uso documentado
- [ ] Dependências listadas
```

### ⚛️ Componente React

```markdown
## Review: Componente [nome]

### Interface
- [ ] Props tipadas com interface
- [ ] Props opcionais bem definidas
- [ ] Event handlers tipados
- [ ] Children prop se necessário

### Implementação
- [ ] Componente funcional
- [ ] Hooks bem utilizados
- [ ] Lógica extraída para custom hook se necessário
- [ ] useMemo/useCallback aplicados

### UI/UX
- [ ] Segue design system
- [ ] Estados (loading, error, empty) tratados
- [ ] Responsivo
- [ ] Acessível

### Testes
- [ ] Render test
- [ ] Interaction tests
- [ ] Props variation tests
```

### 🪝 Custom Hook

```markdown
## Review: Hook [nome]

### API
- [ ] Parâmetros tipados
- [ ] Retorno tipado
- [ ] JSDoc documentando uso
- [ ] Exemplo no comentário

### Implementação
- [ ] Segue regras de hooks
- [ ] Cleanup em useEffect
- [ ] Não causa re-renders desnecessários
- [ ] Tratamento de erros

### Testes
- [ ] Teste de renderização inicial
- [ ] Teste de mudança de estado
- [ ] Teste de cleanup
- [ ] Teste de edge cases
```

### 📡 API Route

```markdown
## Review: API Route [path]

### Segurança
- [ ] Autenticação verificada
- [ ] Autorização validada
- [ ] Rate limiting aplicado
- [ ] Input sanitizado

### Validação
- [ ] Schema de input (Zod/Joi)
- [ ] Tipos de retorno definidos
- [ ] Erros HTTP apropriados

### Performance
- [ ] Operações async/await
- [ ] Timeout configurado
- [ ] Cache aplicável
- [ ] Não bloqueia event loop

### Resiliência
- [ ] Try-catch em operações externas
- [ ] Fallbacks definidos
- [ ] Logs de erro
- [ ] Retry logic se necessário
```

### 🗄️ Schema/Database

```markdown
## Review: Schema/Migration [nome]

### Schema
- [ ] Tipos corretos
- [ ] Constraints apropriadas
- [ ] Indexes onde necessário
- [ ] Relações bem definidas
- [ ] Soft delete se aplicável

### Migration
- [ ] Up migration testada
- [ ] Down migration testada
- [ ] Não perde dados
- [ ] Transaction segura

### Queries
- [ ] N+1 problem evitado
- [ ] Queries otimizadas
- [ ] Prepared statements
```

---

## 🤖 Checklist para IA

Quando a IA fizer code review, ela deve verificar:

```yaml
analysis:
  structure:
    - Verificar estrutura de arquivos
    - Verificar nomenclatura
    - Verificar imports/exports
    
  code_quality:
    - Detectar código duplicado
    - Verificar complexidade ciclomática
    - Identificar long functions
    - Verificar tamanho de arquivo
    
  typescript:
    - Contar uso de 'any'
    - Verificar tipos implícitos
    - Verificar null checks
    
  react:
    - Verificar hooks rules
    - Detectar missing dependencies
    - Verificar keys em listas
    
  performance:
    - Identificar re-renders desnecessários
    - Verificar memoização
    - Verificar bundle size impact
    
  security:
    - Detectar XSS vulnerabilities
    - Verificar input validation
    - Verificar secrets exposure
    
  testing:
    - Verificar cobertura
    - Verificar test quality
    - Verificar mocks
```

---

## 🎯 Severidade de Issues

| Severidade | Descrição | Exemplo | Ação |
|------------|-----------|---------|------|
| 🔴 **Critical** | Quebra funcionalidade ou segurança | XSS vulnerability | **Bloquear merge** |
| 🟠 **High** | Problema sério de qualidade | Memory leak | **Deve corrigir** |
| 🟡 **Medium** | Melhoria importante | Falta de testes | **Recomendado corrigir** |
| 🟢 **Low** | Estilo/ preferência | Nome de variável | **Opcional** |
| 💡 **Suggestion** | Ideia para melhoria | Refactor proposal | **Considerar** |

---

## 📝 Comentários de Review

### Estrutura de Comentário

```
[Nível] [Tipo]: [Descrição]

Explicação detalhada do problema ou sugestão.

**Código atual:**
```typescript
// código problemático
```

**Sugestão:**
```typescript
// código melhorado
```

**Por quê:**
Explicação do porquê da mudança ser necessária.

**Referência:**
Link para documentação ou exemplo.
```

### Exemplos

**Comentário de erro:**
```
🔴 Critical Security: Possível XSS vulnerability

O input do usuário está sendo renderizado sem sanitização.

**Código atual:**
```tsx
dangerouslySetInnerHTML={{ __html: userInput }}
```

**Sugestão:**
```tsx
import DOMPurify from 'dompurify'

<div>{DOMPurify.sanitize(userInput)}</div>
```

**Por quê:**
Renderizar HTML sem sanitização permite ataques XSS.

**Referência:**
[OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
```

**Comentário de sugestão:**
```
💡 Suggestion: Extrair lógica para custom hook

A lógica de fetch está misturada com o componente.

**Sugestão:**
Criar `useChatMessages(chatId)` para separar concerns.

**Por quê:**
- Melhora testabilidade
- Permite reuso
- Componente fica mais simples
```

---

## 🔗 Integração CI/CD

### GitHub Actions

```yaml
# .github/workflows/code-review.yml
name: Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: AI Code Review
        uses: adalink/ai-code-review@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          template: './code-review/templates/comprehensive.md'
          rules: './ai/rules'
          
      - name: Post Review Summary
        if: always()
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs')
            const review = fs.readFileSync('review-summary.md', 'utf8')
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: review
            })
```

---

## 📊 Métricas de Review

### O que medir

- **Tempo médio de review**: Meta < 24h
- **Taxa de aprovação**: Track por autor
- **Issues críticos encontrados**: Trend over time
- **Round trips (iterações)**: Meta < 2
- **Cobertura de testes**: Mínimo 80%

### Dashboard

```yaml
metrics:
  review_time:
    target: "< 24h"
    alert: "> 48h"
    
  approval_rate:
    target: "> 90%"
    
  critical_issues:
    target: "0 per PR"
    
  test_coverage:
    target: "> 80%"
    block: "< 60%"
```

---

## 🎓 Dicas para Revisores

### DO ✅
- Seja construtivo e educado
- Explique o "porquê" não só o "o quê"
- Sugira código, não só aponte problemas
- Aprenda com o código sendo revisado
- Responda rapidamente (< 24h)
- Use exemplos de código

### DON'T ❌
- Seja rude ou agressivo
- Faça comentários subjetivos sem contexto
- Bloqueie por preferência pessoal
- Ignore o contexto do negócio
- Demore demais para revisar
- Aprove sem olhar os testes

---

## 📚 Recursos

- [Conventional Comments](https://conventionalcomments.org/)
- [Google Code Review Guidelines](https://google.github.io/eng-practices/review/)
- [Microsoft Code Review Best Practices](https://docs.microsoft.com/en-us/azure/devops/learn/devops-at-microsoft/code-review-microsoft)
