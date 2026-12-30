---
name: prote-testing
description: Use ao planejar ou criar testes do PROTE, principalmente para regressão, autorização, ownership e isolamento.
compatibility: OpenCode and Codex
---

# Testes do PROTE

Leia:

- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/04-security-and-lgpd.md`

Regras:

- ambiente local ou sandbox;
- contas sintéticas;
- nenhuma produção;
- nenhum SQL destrutivo;
- regressão não altera regra de negócio;
- teste acesso permitido e negado;
- teste isolamento por condutor;
- planeje isolamento por tenant antes da implementação, mas não finja que já existe.
- verifique o runner e o alvo antes de executar comandos; confira se scripts de setup podem modificar banco/schema.
- peça autorização antes de instalar dependência, usar ambiente externo ou realizar operação destrutiva.

Entregue casos unitários, integração e E2E com resultado esperado e lacuna de cobertura.
