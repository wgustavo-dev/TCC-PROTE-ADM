# Guia de uso das IAs no projeto PROTE

Este guia padroniza como usar agentes e skills no projeto PROTE com OpenCode, Codex e outras IAs.

## Estrutura

```text
PROTE/
├── AGENTS.md
├── ai/
│   ├── context/
│   ├── agents/
│   ├── workflows/
│   └── decisions/
├── .opencode/
│   ├── opencode.json
│   └── agents/
├── .codex/
│   ├── config.toml
│   └── agents/
└── .agents/
    └── skills/
```

Arquivos desses diretórios devem ser versionados no Git.

## Configuração inicial

### 1. Clonar o projeto

```bash
git clone <endereço-do-repositório>
cd TCC-PROTE-ADM
```

### 2. Criar uma branch

```bash
git switch -c feat/nome-da-tarefa
```

### 3. Abrir o projeto pela raiz

Abra o diretório que contém:

- `AGENTS.md`
- `ai/`
- `.opencode/`
- `.codex/`
- `.agents/`
- `Back_end/`
- `Front_end/`

Abrir pela raiz permite que os agentes encontrem o contexto central.

## Contexto obrigatório

Toda IA deve iniciar pelo `AGENTS.md` e consultar:

- `ai/context/00-project-overview.md`
- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/04-security-and-lgpd.md`
- `ai/context/06-pending-decisions.md`

Use os demais documentos conforme a tarefa:

- produto: `ai/context/01-product-decisions.md`
- roadmap: `ai/context/05-roadmap.md`
- integrações: `ai/context/07-ai-integrations.md`
- portabilidade: `ai/context/08-portability.md`

## Prompt inicial universal

Use este prompt em qualquer IA:

```text
Atue como agente de desenvolvimento do projeto PROTE.

Antes de analisar ou alterar qualquer coisa:

1. Leia AGENTS.md.
2. Leia ai/context/02-architecture.md.
3. Leia ai/context/03-business-rules.md.
4. Leia ai/context/04-security-and-lgpd.md.
5. Separe confirmado, encontrado no código, proposta e pendente de decisão.
6. Consulte ai/workflows/ antes de planejar ou implementar.

Não invente regras de negócio.
Não execute SQL ou migrations.
Não use dados reais de produção.
Não instale dependências sem autorização.
Não faça alterações destrutivas.
```

## Skills locais

As skills canônicas ficam em:

```text
.agents/skills/
```

### Skills disponíveis

| Skill | Quando usar |
|---|---|
| `prote-domain` | Entender módulos, entidades e regras do domínio |
| `prote-multi-tenancy` | Planejar ou revisar isolamento futuro entre organizações |
| `prote-testing` | Planejar testes unitários, integração ou E2E |
| `backend-development` | Alterar Express, services, controllers e routes |
| `database-migrations` | Planejar alterações estruturais no banco |
| `security-review` | Revisar autenticação, autorização e dados sensíveis |
| `api-design` | Criar ou revisar APIs REST |

### Como pedir uma skill no OpenCode

```text
Use a skill prote-domain.

Analise o fluxo de aprovação de orçamento.
Não altere arquivos.
Separe regras confirmadas de pendências.
```

### Como pedir uma skill no Codex

Quando suportado pela versão instalada:

```text
$prote-domain
$prote-multi-tenancy
$prote-testing
```

Caso não exista invocação explícita, use o mesmo conteúdo no prompt:

```text
Atue usando a skill prote-domain.
Leia os documentos centralizados antes da análise.
Não altere arquivos.
```

## Skills globais opcionais

Uma máquina pode complementar o projeto com skills ECC já instaladas:

- `tdd-workflow`
- `verification-loop`
- `e2e-testing`
- `security-review`
- `backend-patterns`
- `database-migrations`
- `api-design`

O projeto não depende delas para funcionar e não deve referenciar caminhos absolutos dessas instalações.

## Agentes no OpenCode

Os agentes locais ficam em:

```text
.opencode/agents/
```

### Code Architect

```text
Use code-architect.

Analise uma nova funcionalidade de rastreamento.
Liste módulos, entidades, interfaces, dependências e riscos.
Não edite arquivos.
Não considere funcionalidades SaaS como já implementadas.
```

### Code Simplifier

```text
Use code-simplifier.

Simplifique somente:
- Back_end/src/services/service_mensalidade.ts

Preserve o comportamento.
Não remova regras sem evidência.
Não altere banco ou migrations.
```

### Comment Analyzer

```text
Use comment-analyzer.

Compare os comentários das entidades e services alterados com o código real.
Classifique comentários incorretos, desatualizados ou contraditórios.
Não modifique os arquivos.
```

### Security Reviewer

```text
Use security-reviewer.

Revise as alterações atuais.
Procure vulnerabilidades, falhas de autorização e vazamento de dados.
Não acesse produção.
Não imprima secrets.
```

### Test Engineer

```text
Use test-engineer.

Planeje testes para o fluxo de aprovação de orçamento.
Use dados sintéticos.
Não use banco ou credenciais reais.
Não execute operações destrutivas.
```

### Conversation Analyzer

```text
Use conversation-analyzer.

Analise o histórico desta sessão.
Identifique alterações indevidas ou instruções ambíguas.
Não altere AGENTS.md, skills ou agents automaticamente.
```

## Agentes no Codex

Os agentes locais ficam em:

```text
.codex/agents/
```

Exemplo:

```text
Use code_architect em modo read-only.

Analise o fluxo de mensalidades.
Liste dependências, interfaces, riscos e testes necessários.
Não edite arquivos.
```

Exemplo de segurança:

```text
Use security_reviewer.

Revise somente as alterações desta branch.
Verifique autenticação, autorização e isolamento por condutor.
Não execute SQL ou migrations.
```

Exemplo de testes:

```text
Use test_engineer.

Planeje testes unitários e de integração em ambiente sintético.
Não use dados reais.
Não execute comandos destrutivos.
```

## Uso em IAs sem suporte nativo a skills ou agents

Use `AGENTS.md` como instrução principal e defina o papel no prompt.

Exemplo de arquiteto:

```text
Assuma o papel de Code Architect do projeto PROTE.

Leia:
- AGENTS.md
- ai/context/02-architecture.md
- ai/context/03-business-rules.md
- ai/context/04-security-and-lgpd.md

Não edite arquivos.

Analise o impacto da criação de mensalidades mensais.
Separe confirmado, implementado, proposta e pendente.
Liste arquivos, dependências, riscos e testes.
```

Exemplo de revisão:

```text
Assuma o papel de Security Reviewer.

Não altere arquivos.
Não execute SQL.
Não altere banco.
Não instale dependências.
Não use dados reais.

Revise esta branch para problemas de autenticação,
autorização, isolamento de dados e LGPD.
Apresente evidências por severidade.
```

Exemplo de simplificação:

```text
Assuma o papel de Code Simplifier.

Escopo permitido:
- Back_end/src/services/service_mensalidade.ts

Preserve o comportamento.
Não altere banco.
Não remova regras sem teste.
Liste todas as mudanças realizadas.
```

## Workflows

Os workflows ficam em:

```text
ai/workflows/
```

Use o workflow correspondente antes da alteração:

- `analisar-funcionalidade.md`
- `planejar-refatoracao.md`
- `implementar-funcionalidade.md`
- `revisar-seguranca.md`
- `criar-testes.md`
- `investigar-bugs.md`
- `preparar-producao.md`

## Fluxo recomendado

```text
Analisar
  ↓
Planejar
  ↓
Escrever teste
  ↓
Validar RED
  ↓
Implementar
  ↓
Validar GREEN
  ↓
Refatorar
  ↓
Revisar segurança
  ↓
Verificar
  ↓
Criar Pull Request
```

## Prompt padrão para implementação

```text
Tarefa: [descreva somente o solicitado]

Leia:
- AGENTS.md
- ai/context/02-architecture.md
- ai/context/03-business-rules.md
- ai/context/04-security-and-lgpd.md
- ai/workflows/implementar-funcionalidade.md

Instruções:

- Preserve o comportamento atual.
- Não invente regras de negócio.
- Considere isolamento por condutor.
- Não execute SQL ou migrations.
- Não use dados reais.
- Não altere arquivos fora do escopo.
- Siga TDD.
- Confirme RED antes de implementar.
- Confirme GREEN antes de concluir.

Entregue:

- arquivos modificados;
- decisões confirmadas;
- pendências;
- testes executados;
- riscos;
- próximos passos.
```

## Prompt padrão read-only

```text
Revise somente.

Não edite arquivos.
Não execute SQL.
Não altere banco.
Não instale dependências.
Não use dados reais.

Leia AGENTS.md e os documentos relevantes.

Aplique este formato:

- severidade;
- evidência;
- arquivo e linha;
- impacto;
- recomendação;
- teste necessário.
```

## Ordem recomendada dos agentes

### Nova funcionalidade

1. `code-architect`
2. `test-engineer`
3. agente de implementação
4. `security-reviewer`
5. `comment-analyzer`
6. `verification-loop`

### Correção de bug

1. `code-architect`
2. `test-engineer`
3. agente de implementação
4. `silent-failure-hunter`
5. `security-reviewer`
6. `verification-loop`

### Refatoração

1. `code-architect`
2. `test-engineer`
3. `code-simplifier`
4. `comment-analyzer`
5. `verification-loop`

### Segurança

1. `security-reviewer`
2. `prote-multi-tenancy`
3. `database-reviewer`
4. `test-engineer`

## Regras de commits

A IA não deve:

- fazer commit sem revisão;
- fazer force-push;
- alterar a branch principal;
- excluir diretórios;
- resolver conflitos automaticamente;
- gerar migrations sem aprovação;
- alterar dependências sem autorização.

Formato recomendado:

```text
feat: adiciona renovação mensal
fix: corrige aprovação de orçamento
test: cobre isolamento por condutor
refactor: simplifica cálculo de mensalidade
docs: atualiza contexto arquitetural
```

## Checklist diário

### Antes de iniciar

- [ ] Atualizar o repositório.
- [ ] Criar uma branch própria.
- [ ] Informar o objetivo à IA.
- [ ] Informar o escopo permitido.
- [ ] Ler `AGENTS.md`.

### Durante a execução

- [ ] Solicitar plano antes da implementação.
- [ ] Usar skill adequada.
- [ ] Usar agente especializado.
- [ ] Manter alterações pequenas.
- [ ] Não usar dados reais.
- [ ] Não alterar banco sem autorização.

### Antes de finalizar

- [ ] Revisar arquivos modificados.
- [ ] Executar testes disponíveis.
- [ ] Executar build.
- [ ] Revisar segurança.
- [ ] Revisar LGPD e dados sensíveis.
- [ ] Separar pendências de conclusões.
- [ ] Criar ou atualizar Pull Request.

## Template de Pull Request

```markdown
## Objetivo

## Contexto

## Arquivos alterados

## Decisões confirmadas

## Pendências

## Testes executados

- [ ] Build
- [ ] Testes unitários
- [ ] Testes de integração
- [ ] Testes E2E
- [ ] Revisão de segurança

## Migrações ou banco

Nenhuma migration executada / pendência aprovada pelo responsável.

## Riscos

## Regras de negócio novas

Nenhuma / listadas e aprovadas.
```

## Modelo de sessão compartilhada

No início de cada sessão:

```text
Projeto: PROTE ADM
Branch: [informar]
Objetivo: [informar]
Escopo permitido: [arquivos ou módulos]

Leia AGENTS.md.
Leia os documentos necessários em ai/context/.
Use os workflows correspondentes em ai/workflows/.

Antes de editar:

1. confirme o estado atual no código;
2. liste dependências;
3. liste riscos;
4. proponha plano;
5. aguarde aprovação quando houver dúvida.
```

Esse padrão permite que integrantes diferentes usem OpenCode, Codex ou outras IAs mantendo o mesmo contexto, as mesmas restrições e o mesmo processo de desenvolvimento. Não substitui revisão humana ou aprovação para banco, deploy e alterações produtivas.
