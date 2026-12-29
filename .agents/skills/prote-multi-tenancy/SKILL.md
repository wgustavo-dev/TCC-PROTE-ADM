---
name: prote-multi-tenancy
description: Use ao planejar ou revisar isolamento entre organizações no futuro SaaS do PROTE.
metadata:
  compatibility: OpenCode and Codex
---

# Multi-tenancy PROTE

Leia:

- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/04-security-and-lgpd.md`
- `ai/context/06-pending-decisions.md`

O sistema atual não possui tenant confirmado. Não apresente uma organização como já implementada.

Ao analisar uma mudança:

1. identifique onde dados são vinculados ao condutor;
2. determine a entidade proprietária;
3. identifique entradas que podem substituir IDs;
4. marque queries e repositories sem filtro explícito;
5. planeje tenant_id antes da UI;
6. sugira testes negativos de acesso cruzado;
7. não faça migration ou SQL sem autorização.

Produza uma matriz: recurso, proprietário atual, tenant futuro, papel necessário e teste requerido.
