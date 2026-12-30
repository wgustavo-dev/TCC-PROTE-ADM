# Decisões pendentes

Esta lista contém perguntas ainda abertas no material estratégico consolidado. As decisões de produto já registradas estão em [`01-product-decisions.md`](01-product-decisions.md); não volte a apresentá-las como se nada tivesse sido decidido. Aprovação de produto não substitui validação jurídica, segurança ou desenho técnico.

## Produto e comercial

- Quais módulos pertencem ao MVP vendido e quais serão adicionais?
- Portal de responsáveis e rastreamento entram no plano inicial ou em módulos superiores?
- Quais preços, limites numéricos, política de excedente e catálogo de módulos serão testados?
- Como será o convite, verificação, recuperação, autoinscrição e acesso de responsável vinculado a mais de uma organização?
- Qual comportamento operacional exato após trial/tolerância, cancelamento, suspensão e reativação, preservando consulta/exportação?
- Qual gateway será escolhido? Asaas é somente candidato.
- Qual custo mensal por cliente e margem mínima os planos precisam cobrir? Ainda não há cálculo versionado.

## Domínio e permissões

- Como representar escola compartilhada sem conceder acesso aos alunos?
- Como representar condutor que trabalha com organizações diferentes sem misturar dados?
- Como ficam transferência de aluno e histórico operacional/financeiro?
- A qual entidade pertencem mensalidades, despesas e o histórico financeiro após transferência ou encerramento do vínculo?
- Qual é o vínculo responsável–aluno–organização, quem pode aprová-lo e como é revogado?
- Qual papel pode iniciar, pausar, substituir, encerrar ou reabrir uma viagem?
- Haverá papel de administração da plataforma PROTE separado dos papéis da organização? Quais ações excepcionais exigiriam justificativa, aprovação e auditoria?
- Quais estados e transições de viagem são necessários?
- Como exceções de rota, calendário, horários especiais, ausência e substituição afetam viagens?

## Arquitetura e operação

- Como mapear cada entidade atual para organização e preservar ownership durante a migração?
- Quais constraints, índices e estratégia de migration serão usados e como manter rollback/restore?
- Qual tecnologia de aplicativo será escolhida após protótipo de localização em segundo plano?
- Quais provedores de realtime, push, e-mail, scheduler/fila e armazenamento privado serão escolhidos?
- Qual frequência e precisão de localização, regra de início/fim, política de acesso e retenção serão configuradas?
- Como os cenários de carga informados serão validados por medições e testes?

## Segurança, privacidade e governança

- Qual base legal, finalidade e prazo de retenção para cada categoria de dados, especialmente dados de crianças e localização?
- Quem será controlador/operador e quem responde por solicitações de titulares, incidentes e suporte?
- Quais avisos, termos, contratos com fornecedores, procedimentos de acesso/correção/exportação/exclusão e auditoria serão necessários?
- Quem responde por produto, arquitetura, segurança, privacidade, QA, infraestrutura, suporte, implantação e recuperação?

Não implemente rastreamento, billing, acesso de responsáveis, mudança de ownership ou migrations enquanto os bloqueadores correspondentes não estiverem decididos e documentados.
