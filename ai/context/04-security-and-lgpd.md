# Segurança e LGPD

## Dados sensíveis — Encontrados no código

O sistema pode processar:

- nome, telefone e email de usuários;
- senha criptografada;
- CNH de condutor;
- foto de aluno;
- endereço de embarque/desembarque;
- dados escolares;
- dados de responsáveis;
- documentos;
- informações financeiras de mensalidades e despesas.

Dados de menores estão envolvidos no domínio, exigindo avaliação reforçada de privacidade.

## Segurança confirmada parcialmente

- JWT para autenticação.
- bcryptjs para senhas.
- Middleware de autenticação e papéis.
- Exclusão lógica de condutores e monitores.
- Resets de senha com token expiração.
- Upload por Multer.

## Riscos confirmados a revisar

- segredo JWT possui fallback literal `prote_secret`.
- CORS usa `origin: true`.
- reset de senha pode retornar token/link em ambiente não produção.
- falta de confirmação sobre cookies `Secure`, `HttpOnly` e `SameSite` em todos os caminhos.
- falta de suíte completa de testes.
- falta de isolamento formal por organização/tenant.
- falta de centralização completa de autorização em todas as rotas.
- uploads e logs precisam revisão contra vazamento e execução insegura.

## Multi-tenancy — Pendente

Não existe organização/tenant confirmado no código atual.

Antes de SaaS comercial:

- definir um tenant_id canônico;
- vincular usuários e dados operacionais ao tenant;
- aplicar filtros server-side em todas as queries;
- impedir acesso cruzado por IDs fornecidos pelo cliente;
- testar explicitamente isolamento;
- definir plano, limites e autorização por recurso.

## LGPD — Requisitos a definir

Não há base legal, procedimento de titulares, retenção ou exclusão formal confirmado.

A implementação futura deve considerar:

- minimização de dados;
- finalidade e transparência;
- direitos dos titulares;
- proteção de dados de menores;
- retenção e descarte;
- registros de acesso e operação;
- responsabilidades do controlador e operador;
- incidentes e resposta;
- contratos com provedores;
- segurança de uploads e backups.

## Orientação para agentes

- não imprimir dados reais;
- não usar produção em testes;
- não ampliar coleta sem fundamento confirmado;
- não presumir consentimento;
- verificar impacto em menor responsável;
- impedir vazamento em logs e respostas de erro;
- usar dados sintéticos para desenvolvimento.
