# Como usar os agentes e skills

## OpenCode

Os agentes ficam em:

- `.opencode/agents/`

Peça, por exemplo:

- “Use o agent code-architect para planejar...”
- “Use o agent security-reviewer para revisar...”
- “Use o agent test-engineer para criar testes sintéticos...”
- “Use o agent code-simplifier para simplificar apenas os arquivos X.”

As skills ficam em:

- `.opencode/skills/`
- `.agents/skills/`

Mencione pelo ID quando possível, por exemplo:

- `@prote-domain`
- `@prote-multi-tenancy`
- `@prote-testing`
- `@database-migrations`

## Codex

Os agentes ficam em:

- `.codex/agents/*.toml`

O Codex pode receber instruções diretas como:

- “Spawn code_architect read-only...”
- “Use security_reviewer before modifying auth...”
- “Use test_engineer to plan synthetic tests...”

As skills ficam em:

- `.agents/skills/`

Use `$prote-domain`, `$prote-multi-tenancy` ou `$prote-testing` quando o cliente aceitar menção explícita.

## Skills globais ECC opcionais

Se uma máquina tiver ECC global, ela pode complementar os wrappers locais. O projeto continua utilizável sem elas.

Exemplos:

- `tdd-workflow`
- `security-review`
- `backend-patterns`
- `database-migrations`
- `api-design`
- `e2e-testing`
- `verification-loop`

## Dependências de machine local

Não utilize:

- caminhos absolutos do Windows de outro usuário;
- credenciais globais;
- MCP não configurado no repositório;
- plugins não versionados;
- instalações locais sem lockfile.
