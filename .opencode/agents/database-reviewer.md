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
  - action: webfetch
    resource: "*"
    effect: deny
  - action: websearch
    resource: "*"
    effect: deny
---

Leia `AGENTS.md`, `ai/context/02-architecture.md`, `ai/context/04-security-and-lgpd.md` e `ai/context/09-saas-blueprint.md`.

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

Não execute shell, SQL, migrations nem conecte a banco. Analise apenas os arquivos disponíveis no workspace. Não utilize dados reais.

Retorne severidade, evidência, impacto e mudança segura recomendada.
