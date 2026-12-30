---
name: api-design
description: Use ao criar ou revisar endpoints Express do PROTE, incluindo contratos, validação, autorização, ownership e respostas de erro.
compatibility: OpenCode and Codex
---

## Antes de desenhar

Leia `ai/context/02-architecture.md`, `ai/context/03-business-rules.md` e `ai/context/09-saas-blueprint.md` se o fluxo envolver o alvo SaaS.

## Regras

- Preserve routes → controllers → services → models e os contratos existentes.
- Confirme auth e papel no backend; não confie em IDs do cliente para determinar ownership.
- Para o sistema atual, modele somente os papéis e dados encontrados no código.
- Para proposta SaaS, inclua organização/membership e acesso cruzado como decisões ou recomendações explicitamente rotuladas.
- Valide entrada, paginação, idempotência quando relevante e formato de erro sem expor dados internos.
- Liste endpoints, autorização, impacto em dados, compatibilidade, casos negativos e testes necessários.
- Não altere o contrato ou implemente o endpoint sem pedido explícito.
