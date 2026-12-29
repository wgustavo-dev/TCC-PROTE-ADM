---
name: prote-testing
description: Use para planejar ou executar testes sintéticos no PROTE com foco em regressão, autorização e multi-tenancy.
metadata:
  compatibility: OpenCode and Codex
---

# Testes do PROTE

Leia:

- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/04-security-and-lgpd.md`

Use `tdd-workflow`, `e2e-testing`, `verification-loop` e `pr-test-analyzer` quando disponíveis.

Regras:

- ambiente local ou sandbox;
- contas sintéticas;
- nenhuma produção;
- nenhum SQL destrutivo;
- regressão não altera regra de negócio;
- teste acesso permitido e negado;
- teste isolamento por condutor;
- planeje isolamento por tenant antes da implementação, mas não finja que já existe.

Entregue casos unitários, integração e E2E com resultado esperado e lacuna de cobertura.
