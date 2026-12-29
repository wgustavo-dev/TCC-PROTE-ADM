# Manifesto de agentes e skills portáveis

Este diretório define quais componentes globais foram incorporados ao repositório para que outros desenvolvedores não dependam da máquina do criador.

## Convenção

- Componentes autorados para este projeto ficam em `.opencode/agents`, `.codex/agents` e `.agents/skills`.
- Skills locais canônicas ficam em `.agents/skills`; não duplicar as mesmas skills em `.opencode/skills`.
- Componentes globais ECC são referenciados pelo nome e origem.
- Não copie componentes globais inteiros sem licença/autoria confirmada.
- O repositório deve conter instruções próprias suficientes para uso offline básico.

## Agentes portados/adaptados

| Agente no projeto | Equivalente global | Tecnologia/uso | Codex | OpenCode |
|---|---|---|---|---|
| Code Architect | `code-architect` | arquitetura TypeScript/MySQL | TOML | Markdown |
| Code Simplifier | `code-simplifier` | refatoração | TOML | Markdown |
| Comment Analyzer | `comment-analyzer` | comentários/TODO | TOML | Markdown |
| Security Reviewer | `security-reviewer` / `security-review` | segurança/LGPD | TOML | Markdown |
| Test Engineer | `tdd-guide` + `pr-test-analyzer` + `e2e-runner` | testes | TOML | Markdown |
| Conversation Analyzer | `conversation-analyzer` | análise de interações | TOML | Markdown |
| Silent Failure Hunter | `silent-failure-hunter` | falhas silenciosas | adaptável | portável |
| Database Reviewer | `database-reviewer` | schema/queries | adaptável | portável |

## Skills portadas/adaptadas

| Skill | Origem global | Status |
|---|---|---|
| `prote-domain` | projeto | criada |
| `prote-multi-tenancy` | projeto | criada |
| `prote-testing` | projeto + ECC | adaptada |
| `backend-patterns` | ECC | global/recomendada |
| `typescript-patterns` | ECC | global/recomendada |
| `coding-standards` | ECC | global/recomendada |
| `api-design` | ECC | global/recomendada |
| `database-migrations` | ECC | global/recomendada |
| `mysql-patterns` | ECC | global/recomendada |
| `security-review` | ECC | global/recomendada |
| `tdd-workflow` | ECC | global/recomendada |
| `e2e-testing` | ECC | global/recomendada |
| `verification-loop` | ECC | global/recomendada |
| `change-impact` | ECC | global/recomendada |
| `architecture-decision-records` | ECC | global/recomendada |

## Skills não portadas

- frameworks inexistentes no projeto;
- ferramentas não relacionadas ao transporte escolar;
- agentes de nuvem ou fintech sem aplicação atual;
- integrações que exigem contas, plugins ou secrets;
- conteúdo com licença não confirmada no repositório global.

## Resultado esperado

Membros podem trabalhar com contexto e agentes locais do projeto mesmo sem cópia global ECC. Quando uma skill global estiver disponível, ela pode complementar o conjunto local. Nenhum caminho absoluto do autor deve ser usado.
