# Portabilidade de IA

## Objetivo

Qualquer desenvolvedor que clone o PROTE deve receber contexto, agentes e skills suficientes sem depender da máquina do autor.

## Componentes locais obrigatórios

- `AGENTS.md`;
- `ai/context/`;
- `ai/workflows/`;
- `.opencode/agents/`;
- `.opencode/skills/` opcional e não necessário nesta configuração;
- `.codex/agents/`;
- `.agents/skills/`;
- `.codex/config.toml` sem credenciais;
- `.opencode/opencode.json` sem caminhos absolutos.

## Componentes globais opcionais

Uma máquina pode complementar o projeto com skills ECC globais, mas o projeto não deve depender de suas existências para seguir instruções básicas.

Exemplos:

- `tdd-workflow`;
- `security-review`;
- `backend-patterns`;
- `database-migrations`;
- `api-design`;
- `e2e-testing`;
- `verification-loop`.

## Skills portadas por wrapper

São wrappers locais que apontam para os documentos centrais:

- `prote-domain`;
- `prote-multi-tenancy`;
- `prote-testing`.

## Agentes portados por wrapper

São versões locais adaptadas para o PROTE:

- Code Architect;
- Code Simplifier;
- Comment Analyzer;
- Security Reviewer;
- Test Engineer;
- Conversation Analyzer.

## Regra de precedência

- `.agents/skills/` é a fonte canônica compartilhada por OpenCode e Codex.
- Skills globais podem ser usadas como complemento, não como fonte única.
- Nunca referenciar caminhos como `C:\Users\nome\...` ou `/home/nome/...` em arquivos versionados.
- Alterações locais devem ser registradas em `ai/agents/MANIFEST.md`.
