# Segurança, isolamento e privacidade

## Dados tratados ou previstos

O domínio inclui dados de contato, dados financeiros, documentos, imagens, endereços de embarque/desembarque, dados escolares e dados de crianças. Localização e eventos de viagem são parte de uma evolução futura, não capacidades atuais confirmadas. Colete apenas o necessário, explique a finalidade e limite acesso, retenção e compartilhamento.

Este documento orienta desenvolvimento; não é parecer jurídico nem define base legal, controlador/operador, consentimento ou prazo de retenção.

## Riscos observados em leitura estática do código

Os itens abaixo são evidências para priorização, não resultado de pentest nem validação em produção:

- `Back_end/src/server.ts` usa fallback literal se `JWT_SECRET` não estiver configurado e habilita CORS com `origin: true` e credenciais.
- `Back_end/src/routes/route_aluno.ts` define `GET /alunos/:id` sem middleware de autenticação/autorização.
- As rotas de aluno e responsável incluem `MONITOR` em criação, edição e exclusão, contrariando a regra de produto futura consolidada.
- `server.ts` serve `/uploads` como conteúdo estático e executa SQL de inicialização que altera schema/dados; governança de acesso e impacto precisam de revisão.
- A documentação de diagnóstico também aponta riscos de sessão, renderização HTML, exclusões e cobertura de testes. Revalidar cada achado no código antes de tratá-lo como atual.

Não reproduza valores de segredos ou dados pessoais em documentação, logs ou relatórios. Ao relatar um segredo, cite somente arquivo, linha aproximada e tipo do risco.

## Controles obrigatórios para o SaaS

- Autenticar e autorizar no backend; não confiar em IDs de proprietário fornecidos pelo frontend.
- Resolver organização e membership no servidor; filtrar consultas, gravações, tarefas e exports pelo tenant correto.
- Validar relações entre aluno, responsável, organização, viagem, condutor e rota.
- Usar testes negativos de acesso cruzado para leitura, escrita, exclusão e exportação.
- Manter uploads privados, validar tipo/tamanho, impedir execução e controlar expiração/acesso.
- Evitar tokens, dados de menores e informações financeiras em logs e erros.
- Registrar ações administrativas privilegiadas com finalidade e trilha de auditoria.
- Definir backup, restauração, resposta a incidentes e retenção antes de piloto com dados reais.

## Localização

Não coletar localização fora de uma viagem autorizada. Antes de construir: decidir gatilhos de início/fim, pausas, substituições, frequência, precisão, avisos, acesso, retenção e exclusão. Responsáveis só podem ver a viagem relacionada aos alunos cujo vínculo foi autorizado. O prazo de 30 dias aparece como hipótese/decisão estratégica de produto a validar juridicamente e tecnicamente, não como política pronta.

## LGPD e decisões legais pendentes

Antes de qualquer piloto com dados reais de crianças, a equipe deve definir finalidade e base legal por categoria, controlador/operador, aviso de privacidade, direitos de titulares, minimização, retenção/descarte, fornecedores, contratos, acesso de responsáveis e procedimento de incidentes. Dados de saúde/acessibilidade devem ser opcionais quando possível e restritos a quem precisa deles.

Nenhuma informação estratégica autoriza enviar dados pessoais a serviços externos. Use dados sintéticos em desenvolvimento e testes.
