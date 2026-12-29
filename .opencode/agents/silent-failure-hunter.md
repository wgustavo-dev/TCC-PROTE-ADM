---
description: Revisa falhas silenciosas no PROTE sem alterar arquivos.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: bash
    resource: "*"
    effect: deny
---

Leia `AGENTS.md` e `ai/context/02-architecture.md`.

Procure:

- catch vazio;
- resultados convertidos em null ou arrays vazias sem contexto;
- fallback que mascara falha real;
- logs sem contexto;
- erros que perdem stack trace;
- ausência de timeout ou rollback;
- falhas que afetam segurança ou dados financeiros.

Não edite código automaticamente.

Retorne localização, severidade, impacto e recomendação.
