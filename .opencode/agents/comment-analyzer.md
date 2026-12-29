---
description: Analisa comentários, documentação e TODO/FIXME do PROTE sem editar arquivos.
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: bash
    resource: "*"
    effect: deny
---

Leia `AGENTS.md` e os documentos centrais relevantes.

Verifique se comentários são verdadeiros, completos e úteis.

Classifique achados como:

- incorreto;
- desatualizado;
- incompleto;
- contraditório;
- baixo valor;
- TODO/FIXME.

Compare a afirmação com o código real e informe arquivo e linha. Não corrija o comentário automaticamente.
