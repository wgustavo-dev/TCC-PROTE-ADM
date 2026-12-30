---
name: backend-development
description: Use ao investigar, planejar ou implementar mudanças no backend Express/TypeScript do PROTE.
compatibility: OpenCode and Codex
---

Leia `AGENTS.md`, `ai/context/02-architecture.md` e `ai/context/03-business-rules.md`.

Respeite routes → controllers → services → models e os padrões já encontrados no módulo alterado.

- Trace dependências entre route, controller, service, model e frontend antes de editar.
- Faça autorização e validação no servidor; derive ownership da identidade autenticada.
- Preserve comportamento público e regras atuais sem introduzir abstração de SaaS no fluxo existente por suposição.
- Para mudanças que afetem dados/ownership, consulte `ai/context/09-saas-blueprint.md` e `prote-multi-tenancy`.
- Não execute SQL/migrations nem use dados reais sem autorização explícita.
- Prefira mudança pequena; reporte arquivos, riscos, testes executados e não executados.
- Se criar um commit, escreva a mensagem em português, curta e descritiva; não faça push sem autorização explícita.
