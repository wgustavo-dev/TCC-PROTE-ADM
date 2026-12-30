---
name: prote-domain
description: Use para entender regras, entidades, papéis e jornadas atuais ou futuras do PROTE sem misturar decisão de produto com implementação.
compatibility: OpenCode and Codex
---

# Domínio PROTE

Antes da tarefa, leia:

- `ai/context/00-project-overview.md`
- `ai/context/02-architecture.md`
- `ai/context/03-business-rules.md`
- `ai/context/06-pending-decisions.md`
- `ai/context/09-saas-blueprint.md` para arquitetura e produto-alvo.

Regras:

- confirme a implementação no código antes de descrevê-la como existente;
- não invente entidades, relações, fluxos ou papéis;
- condutor e monitor são papéis implementados hoje;
- SaaS e organização são direção de produto da equipe, não implementação atual;
- membership, RBAC organizacional e identidade global exigem desenho técnico e não estão implementados;
- dados de responsáveis, menores e financeiro exigem cuidado.

Ao entregar uma análise, use:

- Decisão de produto da equipe;
- Encontrada no código;
- Proposta/recomendação técnica;
- Pendente de decisão.

Não use “confirmado” sem indicar se é confirmação de produto ou de código. Ao achar conflito, cite evidência e não invente a regra intermediária.
