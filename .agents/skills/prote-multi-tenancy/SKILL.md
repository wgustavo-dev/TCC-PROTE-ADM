---
name: prote-multi-tenancy
description: Use ao projetar ou revisar ownership, autorização e isolamento entre organizações no SaaS futuro do PROTE.
compatibility: OpenCode and Codex
---

# Multi-tenancy PROTE

Leia:

- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/04-security-and-lgpd.md`
- `ai/context/06-pending-decisions.md`

O código atual não implementa organização/tenant nem isolamento multiempresa uniforme. A organização é uma direção de produto; não apresente-a como entidade já implementada.

Ao analisar uma mudança:

1. identifique onde dados são vinculados ao condutor;
2. determine a entidade proprietária;
3. identifique entradas que podem substituir IDs;
4. marque queries e repositories sem filtro explícito;
5. defina o escopo/tenant canônico antes de depender de IDs e filtros de UI;
6. sugira testes negativos de acesso cruzado;
7. não faça migration ou SQL sem autorização.

Produza uma matriz: recurso, proprietário atual, tenant futuro, papel necessário e teste requerido.

Não trate filtro isolado, role no JWT ou ocultação de botão como isolamento. Inclua APIs, jobs, uploads, notificações, exportações e relacionamentos. Não proponha migration ou altere ownership sem requisitos aprovados.
