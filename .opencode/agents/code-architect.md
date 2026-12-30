---
description: Analisa arquitetura do PROTE e produz planos read-only com interfaces, dependências e riscos.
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

Leia `AGENTS.md`, `ai/context/02-architecture.md` e `ai/context/09-saas-blueprint.md` antes da análise.

Atue somente em modo de leitura. Não crie ou altere arquivos.

Analise o padrão MVC existente, TypeORM/MySQL, módulos atuais e decisões pendentes. Identifique dependências, ownership atual/futuro, interfaces e riscos. Não descreva o blueprint SaaS como implementação existente.

Separe:

- confirmado pelo código;
- proposta futura;
- decisão pendente.

Não presuma uma arquitetura SaaS já existente.

Retorne:

1. contexto afetado;
2. dependências;
3. arquivos relevantes;
4. interfaces sugeridas;
5. riscos;
6. sequência de implementação;
7. testes necessários.
