# Instruções gerais — PROTE

Este repositório contém o PROTE ADM, um sistema de gestão de transporte escolar. Esta arquitetura é de fase acadêmica/monolítica atual e não deve ser confundida automaticamente com o SaaS futuro.

## Contexto obrigatório

Antes de implementar ou revisar alterações, leia:

1. `ai/context/00-project-overview.md`
2. `ai/context/02-architecture.md`
3. `ai/context/03-business-rules.md`
4. `ai/context/04-security-and-lgpd.md`
5. `ai/context/06-pending-decisions.md`

Leia também a documentação específica da tarefa:

- Produto e prioridades: `ai/context/01-product-decisions.md`
- Roadmap: `ai/context/05-roadmap.md`
- Integrações de IA: `ai/context/07-ai-integrations.md`

Use os workflows em `ai/workflows/` para tarefas recorrentes.

## Regras fundamentais

- Preserve os padrões existentes em backend MVC, services, controllers, routes e models.
- Não invente regras de negócio, contratos, valores comerciais, funcionalidades ou decisões pendentes.
- Separe “confirmado”, “encontrado no código”, “proposto” e “pendente de decisão”.
- Não considere funcionalidades descritas como propostas como já implementadas.
- Entenda dependências de entidades, serviços, rotas e frontend antes de alterar qualquer fluxo.
- Não aplique SQL, migrations ou alterações no banco sem autorização explícita.
- Não execute comandos destrutivos, drops, resets, force-push ou limpeza irreversível.
- Não instale dependências ou plugins sem solicitação explícita.
- Não adicione credenciais reais ou arquivos `.env` de produção.
- Nunca exponha senhas, tokens, cookies, chaves privadas, CPF, dados de menores ou dados pessoais em logs, respostas ou relatórios.
- Preserve o comportamento existente ao refatorar; mudanças funcionais exigem requisitos claros e testes.
- Priorize segurança, regressões e cobertura de testes.
- Trate toda operação como potencialmente multi-tenant futura: usuários e dados devem pertencer ao condutor/organização correta.
- Não use dados reais de produção em testes.
- Não envie dados pessoais a serviços externos sem autorização.

## Segurança e isolamento

- Autenticação e autorização devem ser verificadas antes de operações sensíveis.
- Nenhum recurso pertencente a um condutor ou monitor pode ser acessado por outro usuário sem regra explícita.
- Prefira filtros por identidade autenticada em repositories e queries.
- Não confie em IDs enviados pelo frontend para selecionar o proprietário dos dados.
- Avalie LGPD, finalidade, minimização, retenção e dados de crianças em novas funcionalidades.

## Implementação

- Faça mudanças pequenas e verificáveis.
- Preserve arquivos e configurações existentes.
- Não altere código funcional nesta etapa de preparação do ambiente de IA.
- Execute somente comandos de leitura, build ou teste autorizados pela tarefa.
- Consulte `AGENTS.md` em subdiretórios caso sejam adicionados.

## Finalização

Ao concluir uma tarefa, informe:

- arquivos modificados;
- comportamento funcional afetado;
- testes executados e seus resultados;
- verificações não realizadas;
- riscos ou pendências restantes;
- decisões de arquitetura que exigem documentação ou aprovação.
