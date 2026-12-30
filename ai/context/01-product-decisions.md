# Decisões de produto

## Estado atual — encontrado no código

- O sistema é uma aplicação administrativa de transporte escolar.
- Existem cadastros e operações para alunos, responsáveis, escolas, condutores, monitores, presença, itinerário, mensalidade, despesa, documento, orçamento e notificações.
- Os papéis de autenticação encontrados são `CONDUTOR` e `MONITOR`.
- Não foram encontrados no código planos, assinaturas, cobrança da plataforma, entitlements ou quotas comerciais.

## Direção consolidada pela equipe

O produto futuro é um SaaS para transporte escolar, com início voltado a transportadores autônomos formalizados e evolução para empresas com vários condutores. A prioridade é administração e gestão financeira. O produto deve centralizar a operação e integrar condutores, monitores e responsáveis.

### MVP operacional recomendado

- alunos, responsáveis, escolas, condutores, monitores e usuários;
- itinerários recorrentes e calendário semanal, com exceções operacionais a detalhar;
- presença, embarque e desembarque;
- mensalidades, despesas e documentos;
- painel administrativo/financeiro e notificações essenciais.

### Candidatos a módulos posteriores ou planos superiores

Rastreamento em tempo real, portal/aplicativo para responsáveis, cobrança automatizada, otimização de rotas, relatórios avançados, filiais e personalização visual. O recorte comercial entre base e adicionais ainda precisa ser aprovado.

## Modelo comercial consolidado em nível conceitual

- Cliente pagante: transportador autônomo ou empresa.
- Monitores e responsáveis têm acesso sem cobrança individual quando vinculados ao plano da organização.
- Modelo híbrido com planos, limites e módulos adicionais.
- Ao atingir uma quota, bloquear novos cadastros excedentes; não apagar os dados existentes.
- Após o trial ou a tolerância de inadimplência, restringir a operação, preservando consulta e exportação conforme a política a definir.
- Trial informado: 30 dias sem cartão; tolerância informada: 7 dias.

Os prazos acima são decisões de produto registradas no material estratégico, não comportamento implementado nem regra legal. Valores, quotas numéricas, catálogo de módulos, política completa de suspensão e termos comerciais permanecem indefinidos. Asaas é apenas um candidato a gateway; não foi selecionado nem integrado.

## Pendências relacionadas

Veja [`06-pending-decisions.md`](06-pending-decisions.md) para preço, limites, composição do MVP, autoinscrição e convite de responsáveis, cobrança, política de suspensão e outros bloqueadores. Veja [`09-saas-blueprint.md`](09-saas-blueprint.md) para o modelo de domínio e o plano de evolução.
