# Guia de uso de agentes e skills

## Comece pelo repositório

Abra o diretório raiz. O `AGENTS.md` orienta toda tarefa e encaminha ao contexto e workflow adequados. Não confie em contexto pessoal fora do clone: decisões e instruções necessárias devem ficar versionadas.

## Rótulos do contexto

- **Encontrado no código:** comportamento observado no estado atual.
- **Decisão de produto da equipe:** direção consolidada, ainda não prova implementação.
- **Proposta técnica:** recomendação que depende de validação/aprovação.
- **Pendente de decisão:** escolha em aberto.

Leia [`ai/context/00-project-overview.md`](../context/00-project-overview.md) e os arquivos obrigatórios em `AGENTS.md`. Para SaaS, consulte [`09-saas-blueprint.md`](../context/09-saas-blueprint.md), o roadmap e as pendências.

## Skills locais

As skills canônicas ficam em `.agents/skills/<id>/SKILL.md` e usam IDs por nome de diretório:

| ID | Uso |
|---|---|
| `prote-domain` | Domínio atual e separação entre decisão de produto e código. |
| `prote-multi-tenancy` | Ownership e isolamento organizacional futuros. |
| `prote-testing` | Testes sintéticos, regressão e autorização. |
| `backend-development` | Padrões backend Express/TypeScript. |
| `database-migrations` | Planejamento de schema e migrações; não as executa sem autorização. |
| `api-design` | Contratos, validação e autorização de endpoints. |
| `security-review` | Revisão estática de segurança e privacidade. |

OpenCode e Codex reconhecem skills em `.agents/skills/` em versões compatíveis. Mencione `@prote-domain` no OpenCode ou `$prote-domain` no Codex quando quiser ativação explícita; disponibilidade de sintaxe pode variar por cliente.

## Agentes

### OpenCode

Definições ficam em `.opencode/agents/*.md`. Os agentes especializados são subagents; use o ID do arquivo, como `code-architect`, `security-reviewer` ou `test-engineer`. Permissões estão no frontmatter, mas podem ser refinadas ou sobrepostas pela configuração da ferramenta/organização.

### Codex

Definições ficam em `.codex/agents/*.toml`. Os TOMLs declaram `name`, `description` e `developer_instructions`. Agentes personalizados herdam o modo de permissão do agente principal. Não trate instruções de texto como sandbox. Agentes read-only desativam `shell_tool` quando o cliente suporta essa chave.

Agentes disponíveis: `code_architect`, `code_simplifier`, `comment_analyzer`, `security_reviewer`, `test_engineer`, `conversation_analyzer`, `database_reviewer` e `silent_failure_hunter`.

### Limites práticos

- Revisores devem reunir evidência e não editar.
- Code Simplifier só atua em escopo explicitamente autorizado.
- Test Engineer usa dados sintéticos; instalação, banco, serviços externos e comandos que podem alterar dados exigem autorização.
- Conversation Analyzer só analisa histórico incluído no contexto ou fornecido pelo usuário.
- Não afirme que agente/skill funciona em runtime sem teste prático; validação estática só comprova estrutura/formato.

## Workflows

Escolha o documento em `ai/workflows/` para analisar funcionalidade, planejar refatoração, implementar, revisar segurança, criar testes, investigar bug ou preparar produção. O workflow não amplia autorização para alterar banco, dados, infraestrutura, dependências ou sistemas externos.

## Fonte e manutenção

As skills do repositório devem ser autossuficientes. Não dependem de ECC global ou pacote privado. Ao incorporar conteúdo de terceiros, registre a origem e licença em `ai/agents/MANIFEST.md`. Quando produto, arquitetura ou segurança mudarem, atualize o contexto relacionado e revise as skills/agentes que apontam para ele.
