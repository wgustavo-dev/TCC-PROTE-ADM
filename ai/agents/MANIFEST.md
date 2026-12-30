# Manifesto de agentes e skills

## Princípios de proveniência

- Os arquivos versionados abaixo são instruções locais escritas/adaptadas para este repositório.
- Nenhuma implementação global de ECC ou de outro terceiro foi copiada intencionalmente para estes diretórios.
- Nomes semelhantes a agentes/skills globais descrevem a finalidade, não provam origem ou equivalência técnica.
- Não há licença de terceiro a declarar para conteúdo próprio do projeto; qualquer futura incorporação de material externo exige registrar URL/origem, versão, licença e mudanças.
- Skills devem permanecer pequenas, autossuficientes e apontar para contexto central; não dependem de pacotes ou skills globais.

## Agentes locais

| Papel | OpenCode | Codex | Perfil esperado |
|---|---|---|---|
| Code Architect | `.opencode/agents/code-architect.md` | `.codex/agents/code-architect.toml` | Leitura/planejamento; shell desabilitado quando suportado. |
| Code Simplifier | `.opencode/agents/code-simplifier.md` | `.codex/agents/code-simplifier.toml` | Edição dentro do escopo autorizado; Codex herda permissões do agente principal. |
| Comment Analyzer | `.opencode/agents/comment-analyzer.md` | `.codex/agents/comment-analyzer.toml` | Revisão read-only; Codex desabilita shell quando suportado. |
| Security Reviewer | `.opencode/agents/security-reviewer.md` | `.codex/agents/security-reviewer.toml` | Revisão estática read-only; Codex desabilita shell quando suportado. |
| Test Engineer | `.opencode/agents/test-engineer.md` | `.codex/agents/test-engineer.toml` | Planejamento/criação/execução sintética conforme autorização e sandbox herdados. |
| Conversation Analyzer | `.opencode/agents/conversation-analyzer.md` | `.codex/agents/conversation-analyzer.toml` | Analisa somente histórico fornecido; sem shell/memórias quando suportado. |
| Silent Failure Hunter | `.opencode/agents/silent-failure-hunter.md` | `.codex/agents/silent-failure-hunter.toml` | Revisão read-only de erros/fallbacks; shell desabilitado quando suportado. |
| Database Reviewer | `.opencode/agents/database-reviewer.md` | `.codex/agents/database-reviewer.toml` | Revisão read-only; não executa comandos ou SQL. |

## Skills locais

As sete skills em `.agents/skills/` são do projeto e têm um diretório por ID. OpenCode e Codex usam o padrão `SKILL.md`; cada ferramenta tem descoberta e semântica próprias. OpenCode descobre `.agents/skills` automaticamente. Codex exige versão/cliente compatível; não presumir que a invocação explícita ou agentes personalizados funcionam em todo cliente.

| Skill | Finalidade | Origem |
|---|---|---|
| `prote-domain` | Domínio e status de afirmações PROTE. | Conteúdo próprio do projeto. |
| `prote-multi-tenancy` | Ownership e isolamento futuro. | Conteúdo próprio do projeto. |
| `prote-testing` | Testes sintéticos e regressão. | Conteúdo próprio do projeto. |
| `backend-development` | Padrões backend existentes. | Conteúdo próprio do projeto. |
| `database-migrations` | Planejar schema e migrações seguras. | Conteúdo próprio do projeto. |
| `api-design` | Contratos e controles de endpoints. | Conteúdo próprio do projeto. |
| `security-review` | Revisão de segurança e LGPD. | Conteúdo próprio do projeto. |

## Configuração

- `.opencode/opencode.json` mantém apenas schema; agentes e skills estão nos diretórios descobertos pela ferramenta.
- `.codex/config.toml` limita threads concorrentes. Não configura provider, autenticação, MCP ou credenciais.
- Os controles de segurança são específicos da ferramenta e podem ser sobrepostos por configuração de usuário/organização. Validar em runtime antes de afirmar isolamento de permissões.
