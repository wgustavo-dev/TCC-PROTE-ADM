# Visão geral do PROTE ADM

## Como ler este contexto

Cada afirmação deve ser entendida por sua origem:

- **Encontrado no código:** comportamento observado no repositório atual.
- **Decisão de produto da equipe:** direção consolidada nos materiais estratégicos fornecidos; isso não prova que o comportamento exista no código.
- **Proposta técnica:** recomendação de desenho ainda sujeita a validação e aprovação.
- **Pendente de decisão:** pergunta que precisa de resposta antes de fechar o desenho ou implementar o fluxo.

Ao encontrar conflito, não transforme uma proposta em fato. Verifique o código para descrever o estado atual e registre decisões de produto separadas das escolhas técnicas.

## Produto atual — encontrado no código

PROTE ADM é uma aplicação administrativa para transporte escolar, com backend Node.js/TypeScript, Express, TypeORM/MySQL e frontend HTML, CSS e JavaScript servido pelo backend. O repositório contém módulos de alunos, responsáveis, escolas, condutores, monitores, presenças, itinerários, mensalidades, despesas, orçamentos, documentos, notificações e dashboard.

O modelo atual usa os papéis `CONDUTOR` e `MONITOR`. Há alguns vínculos por condutor, mas não existe uma organização/tenant canônica nem isolamento multiempresa uniforme. A presença de vários condutores ou filtros em alguns serviços não significa que o sistema ofereça isolamento seguro entre clientes.

## Direção futura — decisão de produto da equipe

O PROTE deve evoluir para um SaaS de transporte escolar, começando por transportadores autônomos formalizados e preparado para operações com vários condutores. O foco inicial é organização administrativa e financeira. A organização será a unidade que administra e contrata a operação; responsáveis poderão ter identidade global e relações com alunos em mais de uma organização.

O MVP operacional recomendado inclui cadastros, operação de rotas recorrentes, presenças, embarque/desembarque, finanças, documentos, painel, calendário e notificações essenciais. Rastreamento em tempo real e portal/aplicativo de responsáveis dependem de decisões de produto, desenho operacional, privacidade, validação técnica e custo.

## Limite entre visão e implementação

Organizações, memberships, identidade global de responsáveis, RBAC por organização, planos, assinaturas, limites, portal e rastreamento são conceitos de destino; não são capacidades comprovadas no código atual. Consulte [`09-saas-blueprint.md`](09-saas-blueprint.md) para o desenho proposto e [`06-pending-decisions.md`](06-pending-decisions.md) para bloqueadores ainda abertos.

Os materiais estratégicos usados para consolidar esta visão foram fornecidos fora do repositório. Este documento e o blueprint são o resumo versionado para colaboradores; se a equipe alterar uma decisão, atualize o contexto e registre a origem e o estado da mudança.
