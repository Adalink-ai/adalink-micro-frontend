# 🤝 Contributing Guide

Obrigado por contribuir com o projeto de arquitetura micro-frontend da Adalink!

## 🚀 Primeiros Passos

1. **Leia a documentação**
   - [README.md](./README.md) - Visão geral
   - [docs/architecture/](./docs/architecture/) - Arquitetura
   - [ai/rules/](./ai/rules/) - Regras de código

2. **Configure o ambiente**
   ```bash
   git clone https://github.com/Adalink-ai/adalink-micro-frontend.git
   cd adalink-micro-frontend
   pnpm install
   ```

## 📋 Como Contribuir

### Reportar Issues

1. Verifique se a issue já existe
2. Use o template apropriado:
   - 🐛 Bug Report
   - ✨ Feature Request  
   - 📚 Documentation
   - 🤔 Question

### Enviar Pull Requests

#### 1. Crie uma Branch

```bash
# Features
feat/nome-da-feature

# Bug fixes
fix/nome-do-bug

# Documentation
docs/nome-da-doc

# Refactoring
refactor/nome-do-refactor
```

#### 2. Faça suas Alterações

- Siga as [regras de código](./ai/rules/)
- Mantenha commits atômicos
- Escreva mensagens de commit claras

#### 3. Execute Checks

```bash
# Linting
pnpm lint

# Type checking
pnpm typecheck

# Testes
pnpm test

# Build
pnpm build
```

#### 4. Crie o PR

Use o template de PR e preencha:
- Descrição do que foi feito
- Por que foi feito
- Como testar
- Screenshots (se UI)

## 📝 Padrões de Commit

Usamos [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Tipos

- **feat**: Nova feature
- **fix**: Bug fix
- **docs**: Documentação
- **style**: Formatação (sem mudança de código)
- **refactor**: Refatoração
- **test**: Testes
- **chore**: Manutenção/build

### Exemplos

```
feat(architecture): add ADR for state management

docs(rules): update React hooks rules

fix(code-review): resolve template rendering issue
```

## 🏗️ Estrutura de Branches

```
main
├── develop
│   ├── feat/feature-1
│   ├── feat/feature-2
│   └── fix/bug-1
├── docs/update-readme
└── refactor/cleanup
```

## ✅ Checklist de PR

Antes de submeter:

- [ ] Código segue as regras do projeto
- [ ] Documentação atualizada
- [ ] Testes passam
- [ ] Build passa
- [ ] Sem warnings de lint
- [ ] PR template preenchido
- [ ] Revisores atribuídos

## 🧪 Testes

### Rodar Testes

```bash
# Todos
pnpm test

# Watch mode
pnpm test:watch

# Coverage
pnpm test:coverage

# Específico
pnpm test Button.test.tsx
```

### Estrutura de Testes

```
__tests__/
├── unit/           # Testes unitários
├── integration/    # Testes de integração
└── e2e/           # Testes end-to-end
```

## 📚 Documentação

### Onde Documentar

- **README.md**: Visão geral do projeto
- **docs/**: Documentação técnica detalhada
- **ai/**: Regras e configurações para IA
- **ADR/**: Decisões arquiteturais
- **code-review/**: Templates e processos

### Formato

Usar Markdown com:
- Títulos claros
- Exemplos de código
- Diagramas (Mermaid)
- Links cruzados

## 🔍 Code Review

### Processo

1. **Auto-review**: Revise seu próprio código
2. **IA Review**: Rode ferramentas de análise
3. **Peer Review**: Solicite review de outro dev
4. **Ajustes**: Faça alterações necessárias
5. **Aprovação**: Merge após aprovação

### Critérios de Aprovação

- ✅ Passa em todos os checks
- ✅ Segue padrões do projeto
- ✅ Documentação adequada
- ✅ Testes cobrem mudanças
- ✅ Sem regressões

## 🐛 Reportando Bugs

### Template

```markdown
## Descrição
Descrição clara do bug

## Reprodução
1. Passo 1
2. Passo 2
3. Passo 3

## Comportamento Esperado
O que deveria acontecer

## Comportamento Atual
O que está acontecendo

## Screenshots
Se aplicável

## Ambiente
- OS: [ex: Windows 11]
- Node: [ex: 18.15.0]
- Browser: [ex: Chrome 120]
```

## 💡 Sugerindo Features

### Template

```markdown
## Descrição
Descrição da feature

## Motivação
Por que é necessária

## Solução Proposta
Como implementar

## Alternativas Consideradas
Outras opções

## Impacto
Que áreas afeta
```

## 🏅 Boas Práticas

### DO ✅

- Seja respeitoso
- Documente decisões
- Escreva testes
- Faça commits pequenos
- Solicite ajuda quando necessário
- Aprenda com feedback

### DON'T ❌

- Submeta código quebrado
- Ignore testes
- Faça PRs gigantes
- Merge sem review
- Use commits genéricos ("fix stuff")

## 📞 Canais de Comunicação

- **Issues**: Discussões técnicas
- **Discussions**: Ideias e perguntas
- **Slack**: Comunicação rápida
- **Email**: adalink@adalink.ai

## 📄 Licença

Ao contribuir, você concorda que suas contribuições serão licenciadas sob a mesma licença do projeto.

## 🙏 Agradecimentos

Agradecemos todas as contribuições, desde correções de typos até features complexas!

---

Dúvidas? Abra uma issue ou entre em contato!
