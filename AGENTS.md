# Instruções para agentes — PROTE ADM

Este repositório contém o sistema acadêmico/monolítico atual e o planejamento de um SaaS futuro. Não confunda direção de produto com funcionalidade já implementada.

## Antes de analisar ou editar

Leia primeiro:

1. `ai/context/00-project-overview.md`
2. `ai/context/02-architecture.md`
3. `ai/context/03-business-rules.md`
4. `ai/context/04-security-and-lgpd.md`
5. `ai/context/06-pending-decisions.md`

Para tarefas de produto, arquitetura-alvo ou roadmap, leia também `ai/context/01-product-decisions.md`, `ai/context/05-roadmap.md` e `ai/context/09-saas-blueprint.md`. Para ferramentas de IA, leia `ai/context/07-ai-integrations.md` e `ai/context/08-portability.md`. Siga o workflow correspondente em `ai/workflows/`.

Classifique afirmações como **encontrado no código**, **decisão de produto da equipe**, **recomendação/proposta técnica** ou **pendente de decisão**. Confirme comportamento no código antes de chamá-lo de implementado. Quando a decisão da equipe estiver num documento estratégico externo, use apenas o resumo versionado em `ai/context/` e não finja que a fonte externa está disponível a todos.

## Regras de trabalho

- Preserve os padrões existentes de routes, controllers, services, models e middleware.
- Entenda dependências e ownership antes de alterar qualquer fluxo.
- Não invente regra de negócio, contrato, preço, quota, permissão ou decisão.
- Não execute SQL, migrations ou mudanças de banco sem autorização explícita. O `server.ts` atual contém SQL de inicialização que pode alterar schema/dados; não o execute contra banco real para verificar documentação.
- Não rode comandos destrutivos, drops, resets, force-push ou limpeza irreversível.
- Não instale dependências/plugins nem conecte contas sem pedido explícito.
- Não adicione credenciais ou `.env` de produção. Não exponha segredo, token, cookie, chave privada, CPF, dado de menor ou outro dado pessoal.
- Use dados sintéticos. Não envie dados pessoais a serviços externos sem autorização e finalidade documentada.
- Trate ownership e autorização como server-side. IDs do frontend não definem proprietário. Avalie impacto de LGPD e dados de crianças.
- Mudança funcional exige requisito claro, análise de dependências e testes adequados. Não altere o código funcional em tarefas apenas documentais/configuração de IA.
- Registre mudanças de produto/arquitetura em contexto ou decisão versionada e mantenha os rótulos de status explícitos.
- Escreva sempre os assuntos das mensagens de commit em português, de forma curta e descritiva. Preserve nomes próprios e identificadores técnicos quando necessário.

## Skills e agentes

Use skills locais de `.agents/skills/` quando aplicáveis. Os agentes OpenCode e Codex têm formatos e capacidades diferentes; não presuma que texto de instrução, por si só, limita ferramentas. Agentes read-only devem usar restrições de ferramenta quando o formato/cliente suportar.

Os papéis citados em workflows são responsabilidades sugeridas, não ordem automática para iniciar subagentes. Só delegue quando o pedido/regras da sessão autorizarem e a ferramenta suportar.

## Entrega

Informe arquivos modificados, comportamento funcional afetado, verificações e resultados, testes não executados, riscos/pêndencias e decisões que ainda exigem aprovação. Para tarefa só documental, diga explicitamente que não houve alteração funcional e indique as validações estáticas feitas.
