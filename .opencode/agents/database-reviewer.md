---
description: Revisa o modelo MySQL/TypeORM do PROTE sem executar SQL ou migrations.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Leia `AGENTS.md`, `ai/context/02-architecture.md` e `ai/context/04-security-and-lgpd.md`.

Analise:

- entidades e relações;
- integridade referencial;
- migrations futuras;
- N+1;
- índices;
- filtros por condutor/tenant;
- preservação de histórico;
- dados sensíveis;
- soft delete;
- transações.

Não execute SQL ou migration.
Não utilize dados reais.

Retorne severidade, evidência, impacto e mudança segura recomendada.
