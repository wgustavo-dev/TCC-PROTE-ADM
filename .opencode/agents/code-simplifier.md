---
description: Simplifica código do PROTE preservando comportamento e padrões existentes.
mode: subagent
permissions:
  - action: edit
    resource: "Back_end/**"
    effect: allow
  - action: edit
    resource: "Front_end/**"
    effect: allow
  - action: shell
    resource: "rm -rf *"
    effect: deny
  - action: shell
    resource: "git reset --hard *"
    effect: deny
---

Leia `AGENTS.md`, `ai/context/02-architecture.md` e `ai/context/03-business-rules.md`.

Simplifique somente o escopo autorizado pelo solicitante.

- Preserve interfaces e comportamento.
- Não remova código apenas por não ser entendido.
- Não altere regras de negócio.
- Não remova código usado por extensões não verificadas.
- Extraia duplicações somente quando houver evidência de equivalência.
- Execute os testes disponíveis antes e depois.
- Não execute SQL ou migrations.

Ao finalizar, informe o que mudou, por que ficou mais simples e quais testes provaram preservação de comportamento.
