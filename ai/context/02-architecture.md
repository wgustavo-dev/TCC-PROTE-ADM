# Arquitetura

## Arquitetura atual — Confirmada

- Backend Node.js com TypeScript.
- Express como servidor HTTP e servidor de arquivos estáticos.
- MVC organizado em models, services, controllers e routes.
- TypeORM com MySQL.
- `synchronize: false` no DataSource.
- Frontend HTML, CSS e JavaScript puro servido pelo backend.
- JWT para autenticação.
- bcryptjs para senha.
- Multer para uploads.
- Resend para recuperação de senha.

## Entradas principais

- `Back_end/src/server.ts`: configuração do Express, middleware e inicialização.
- `Back_end/src/routes/index.ts`: registro das rotas.
- `Back_end/src/config/database.ts`: DataSource MySQL.
- `Back_end/src/models/`: entidades TypeORM.
- `Back_end/src/services/`: regras e acesso a dados.
- `Back_end/src/controllers/`: adaptação HTTP.
- `Back_end/src/middleware/`: autenticação e papel.
- `Front_end/public/`: páginas HTML, CSS e JavaScript.

## Entidades confirmadas

- Condutor
- Monitor
- Responsável
- Aluno
- Escola
- Orçamento
- Presença
- Mensalidade
- Despesa
- Documento
- Itinerário
- Linha de trajeto
- Notificação

## Relacionamentos confirmados

- aluno pertence a responsável;
- aluno pertence a condutor quando informado;
- aluno pertence a escola;
- monitor pertence a condutor;
- presença pertence a aluno;
- mensalidade pertence a aluno;
- documento pertence a condutor;
- orçamento pertence a condutor quando informado;
- despesa não possui FK confirmada em toda a documentação atual.

## Autenticação confirmada

- perfis `CONDUTOR` e `MONITOR` no JWT;
- monitor resolve o condutor associado no backend;
- token pode chegar por Bearer ou cookie;
- rotas têm middleware de autenticação e, em alguns casos, papel.

## Arquitetura desejada — Proposta

Antes da comercialização como SaaS, a arquitetura precisa evoluir para incluir:

- organização/tenant;
- usuário independente de condutor;
- memberships;
- roles e permissões granulares;
- vínculo obrigatório de dados operacionais ao tenant;
- limites por plano;
- migrations versionadas;
- testes de integração e isolamento;
- observabilidade;
- integração com portal responsável;
- separação ou retenção do frontend atual conforme decisão.

Essa arquitetura futura não está implementada.
