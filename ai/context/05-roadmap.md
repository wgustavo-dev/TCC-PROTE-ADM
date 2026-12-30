# Roadmap de evolução

Este é um plano de fases, sem datas ou estimativas de duração. As dependências e critérios abaixo são planejamento, não funcionalidades existentes. Segurança, privacidade e testes continuam em todas as fases.

| Fase | Objetivo | Pré-requisitos | Critério de saída |
|---|---|---|---|
| 1. Estabilização de segurança | Tratar autenticação, sessões, autorização, CORS/CSRF, XSS, uploads e exclusões perigosas. | Escopo e matriz de permissão aprovados. | Endpoints críticos protegidos e testes negativos cobrindo permissões. |
| 2. Produto e domínio | Fechar MVP, organização, responsável–aluno–organização, rotas, viagens, papéis e estados. | Decisões dos responsáveis de produto. | Glossário, jornadas e critérios de aceite aprovados. |
| 3. Base de engenharia | Configurar testes, CI, migrations, ambientes, logs, observabilidade e backup/restore. | Fase 1 e decisões da fase 2. | Migrations reproduzíveis; build/testes automatizados; restauração testada. |
| 4. Identidade e organizações | Projetar identidade, organizações, memberships, convites e migração dos dados atuais. | Fases 2 e 3. | Dois tenants isolados em leituras, gravações, exclusões, relações, jobs e exports. |
| 5. RBAC e ownership | Aplicar papéis por organização, ownership e permissões por ação. | Fase 4. | Matriz executável de permissões; API e interface coerentes. |
| 6. Modelo operacional | Consolidar aluno, responsável, escola, condutor, veículo, rota recorrente, exceção e viagem. | Fases 2–5. | Fluxos e histórico consistentes sem acesso cruzado. |
| 7. MVP administrativo | Entregar cadastros, calendário, presença, embarque/desembarque, finanças, documentos e avisos essenciais. | Fases 5 e 6. | Jornadas críticas cobertas por testes sintéticos e histórico preservado. |
| 8. Planos e quotas | Modelar trial, assinatura, módulos, entitlements, limites, suspensão, consulta e exportação. | Decisões comerciais e fases 4–7. | Direitos e quotas validados no servidor; dados existentes preservados. |
| 9. Portal de responsáveis | Implementar convite, vínculo, revogação e acesso aos próprios alunos. | Fases 4–8 e revisão LGPD. | Testes provam acesso somente a vínculos ativos e autorizados. |
| 10. Prova técnica de localização | Testar segundo plano em Android/iOS, tela bloqueada, reinício, bateria e encerramento. | Modelo de viagem e decisões de privacidade. | Protótipo demonstra início/fim confiáveis e não coleta fora da viagem. |
| 11. Rastreamento | Considerar realtime, avisos de aproximação e histórico sob política de retenção. | Fase 10, segurança, LGPD e decisão comercial. | Responsável vê somente viagem autorizada; coleta encerra e expira corretamente. |
| 12. Módulos adicionais | Avaliar cobrança automatizada, otimização, relatórios, filiais e personalização. | MVP estável, entitlements e métricas. | Acesso controlado pelo plano e comportamento documentado/testado. |
| 13. Piloto e operação comercial | Validar suporte, carga, contratos, privacidade, incidentes e recuperação. | Fases críticas concluídas. | Critérios de prontidão aprovados; sem bloqueadores legais ou operacionais críticos. |

## Ordem de execução

Estabilizar riscos e fechar o domínio antes da migração. Preparar testes e migrations antes de multi-tenancy. Comprovar isolamento antes de disponibilizar painel SaaS, cobrança ou localização. Validar a tecnologia móvel com protótipo antes de prometer rastreamento.

O desenho inicial recomendado é monólito modular com banco compartilhado, controlando custo por métricas. Os cenários de 50 organizações/1.500 alunos/300 usuários simultâneos em 12 meses e 150/4.500/900 em 24 meses são estimativas informadas pela equipe, não metas contratadas nem capacidade demonstrada. Não há prazo, orçamento atualizado ou justificativa observada para microserviços.

Veja [`09-saas-blueprint.md`](09-saas-blueprint.md) para arquitetura-alvo, escopo comercial e critérios de segurança. Veja [`06-pending-decisions.md`](06-pending-decisions.md) antes de fixar qualquer fase que dependa de uma decisão aberta.
