# Blueprint do SaaS PROTE — alvo proposto

## Autoridade e limites

Este blueprint consolida a direção de produto informada pela equipe e recomendações técnicas dos documentos estratégicos fornecidos. É uma referência versionada para planejamento; não é uma especificação aprovada em todos os detalhes, não altera o código atual e não substitui validação jurídica, de segurança, operação ou capacidade.

Use estas categorias:

- **Direção de produto da equipe:** decisão reportada como consolidada.
- **Recomendação técnica:** ponto de partida proposto, sujeito a desenho e aprovação.
- **Pendente:** precisa de definição antes de implementar.
- **Atual:** confirmado somente quando observado no código.

## Produto e operação

### Direção de produto da equipe

- SaaS de transporte escolar, começando por transportadores autônomos formalizados e preparado para empresas com vários condutores.
- Prioridade: organização administrativa e gestão financeira.
- Organização é a unidade contratante e administradora da operação.
- Monitor e responsável não pagam uma assinatura individual quando vinculados ao plano da organização.
- Plano híbrido com limites e módulos adicionais; preços e quotas numéricas continuam pendentes.
- Trial de 30 dias sem cartão e tolerância de inadimplência de 7 dias foram informados como decisões consolidadas.
- Quando atingir limite, bloquear novos cadastros excedentes sem apagar dados existentes. Após trial/tolerância, preservar consulta/exportação conforme política final.

### MVP recomendado

Cadastros de alunos, responsáveis, escolas, condutores, monitores e usuários; itinerários recorrentes/calendário; presença e embarque/desembarque; mensalidades, despesas e documentos; painel e notificações essenciais.

Portal/aplicativo de responsáveis, rastreamento, cobrança automatizada, otimização de rotas, relatórios avançados, filiais e personalização precisam de recorte comercial próprio. A equipe ainda deve decidir o que é base ou adicional.

## Domínio-alvo proposto

```mermaid
flowchart LR
    U[Identidade global] --> M[Membership e papel]
    M --> O[Organização contratante]
    O --> OP[Operação]
    OP --> C[Condutores e monitores]
    OP --> R[Rotas recorrentes]
    R --> V[Viagens e eventos]
    OP --> A[Alunos]
    G[Responsável global] --> L[Vínculo autorizado]
    L --> A
    L --> O
    O --> S[Plano e assinatura]
    S --> E[Entitlements e quotas]
    V --> LOC[Localização futura]
```

Elementos a projetar, não entidades implementadas:

- identidade global e membership por organização, com papel e estado;
- organização que administra a operação e a assinatura;
- responsável global, separado dos vínculos com aluno e organização;
- alunos, escola, condutores, monitores, veículos e relações de ownership;
- rota recorrente separada da viagem datada e seus eventos;
- plano, assinatura, módulos, entitlements e quotas;
- auditoria, notificações e storage privado.

Escolas podem ser compartilháveis, mas compartilhamento não concede acesso a dados de aluno. Um responsável pode acompanhar em mais de uma organização somente por vínculo autorizado para cada relação. O formato de memberships, papéis, chaves/constraints, histórico e migração deve ser aprovado antes de alterar schema.

## Autorização e isolamento

Em cada operação, o backend deve resolver a organização ativa pelo contexto autenticado; validar membership ativo, papel, ação, ownership de cada entidade relacionada e entitlement/quota quando aplicável. Não aceitar `organization_id` do frontend como prova de propriedade. Isso vale para API, tarefas agendadas, exports, uploads e notificações.

O teste de isolamento precisa cobrir ao menos dois tenants e leitura, criação, alteração, exclusão, relações, tarefas e exportação. Respostas não devem revelar se IDs de outra organização existem. A UI não é fronteira de segurança.

## Separação de conceitos

| Conceito | Pergunta | Exemplo conceitual |
|---|---|---|
| Identidade | Quem autenticou? | Pessoa com conta global. |
| Membership/papel | O que pode fazer nesta organização? | Monitor registra presença. |
| Entitlement | O que a organização contratou? | Módulo de relatórios ativo. |
| Quota | Quanto pode usar? | Limite de alunos ativos. |
| Feature flag | O que está em rollout técnico? | Recurso em teste gradual. |

Feature flags não substituem autorização nem contratação. O backend valida entitlement e quota; ocultar botão é apenas experiência de interface.

## Arquitetura recomendada

Começar com monólito modular e banco compartilhado, organizando módulos de identidade/acesso, operação, financeiro, comercial e plataforma. A recomendação de banco/schema compartilhado reduz custo e operação, mas requer filtros server-side completos, constraints apropriadas e testes de isolamento. Não há justificativa atual para microserviços sem medições ou requisito concreto.

Requisitos antes de pilotar: migrations reproduzíveis, ambientes separados, HTTPS, segredos fora do repositório, backup e restore testados, uploads privados, logs sem PII, observabilidade mínima, gestão de incidentes, controles de acesso e testes de autorização.

## Viagem e localização

Rota recorrente representa planejamento; viagem representa execução. Estados candidatos como planejada, iniciada, em andamento, suspensa, encerrada, cancelada e substituída são apenas proposta até a equipe fechar transições e permissões. Definir como ausências, eventos, exceções e substituições se relacionam.

Não coletar GPS durante todo o expediente por padrão. Definir início/fim por viagem, pausas, substituições, aviso visível, frequência, precisão, acesso ao histórico, retenção e exclusão. O histórico de 30 dias é uma hipótese de produto sujeita a avaliação legal e técnica. Fazer protótipo Android/iOS em segundo plano antes de escolher framework ou prometer realtime.

## Escala e custo

Foram informados cenários de referência — não compromissos nem capacidade comprovada — de 50 organizações, 1.500 alunos e 300 usuários simultâneos em 12 meses; e 150 organizações, 4.500 alunos e 900 simultâneos em 24 meses. Revalidar por teste de carga e métricas antes de selecionar infraestrutura. A estimativa de orçamento constante nos materiais estratégicos pode envelhecer; obter preços atuais antes de contratar. Nenhum provedor está aprovado por este documento.

## Critério de prontidão para piloto com dados reais

- isolamento demonstrado por testes negativos em fluxos e jobs;
- matriz de permissões aprovada e aplicada no backend;
- sessões e logout revisados; uploads privados e validados;
- migrations, backup e restauração testados em ambiente sintético;
- logs sem tokens/PII; retenção e acesso definidos;
- procedimentos de titulares, incidentes, suporte e reversão definidos;
- localização desligada fora de viagem e acesso do responsável restrito a vínculos autorizados;
- planos/quota verificados no servidor e estado de suspensão preserva dados;
- revisão jurídica e de privacidade concluída para o escopo do piloto.

## Plano de entrega

Veja [`05-roadmap.md`](05-roadmap.md) para fases e critérios de saída. Questões que bloqueiam as fases estão em [`06-pending-decisions.md`](06-pending-decisions.md). A arquitetura encontrada no repositório está em [`02-architecture.md`](02-architecture.md).
