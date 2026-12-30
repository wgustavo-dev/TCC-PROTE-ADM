---
name: database-migrations
description: Use ao planejar mudanças de schema, migrations ou transição de dados do PROTE.
compatibility: OpenCode and Codex
---

Leia `AGENTS.md`, `ai/context/02-architecture.md`, `ai/context/04-security-and-lgpd.md` e `ai/context/09-saas-blueprint.md`.

Antes de propor migration:

1. Compare schema, entities e consultas afetadas; não presuma que `synchronize: false` significa que o startup não altera o banco.
2. Defina ownership e restrições de integridade, inclusive chaves compostas onde forem justificadas.
3. Planeje backfill, validação, compatibilidade e rollback sem perda de histórico.
4. Use dados sintéticos e banco isolado.

Planejamento não autoriza aplicar migration, SQL, inicialização mutável ou alteração de banco. Peça autorização explícita antes de executar qualquer uma delas.
