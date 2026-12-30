# Arquitetura

## Arquitetura atual — encontrada no código

- Backend Node.js/TypeScript com Express, organizado em routes, controllers, services, models, middleware e config.
- TypeORM com MySQL; o DataSource declara `synchronize: false`.
- Frontend HTML/CSS/JavaScript servido pelo backend.
- JWT e papéis `CONDUTOR`/`MONITOR`; uploads tratados com Multer; recuperação de senha usa Resend.
- Entidades atuais incluem Condutor, Monitor, Responsável, Aluno, Escola, Orçamento, Presença, Mensalidade, Despesa, Documento, Itinerário, Linha de trajeto e Notificação.

Entradas principais: `Back_end/src/server.ts`, `Back_end/src/routes/`, `Back_end/src/controllers/`, `Back_end/src/services/`, `Back_end/src/models/`, `Back_end/src/middleware/` e `Front_end/public/`.

### Limites arquiteturais observados

- Não há entidade Organization/Tenant ou membership confirmada no código.
- Os vínculos e filtros por condutor variam por módulo; devem ser verificados por fluxo, sem presumir isolamento uniforme.
- `synchronize: false` não significa ausência de mutação de schema: `server.ts` ainda contém SQL de inicialização que altera schema e dados. Não execute esse fluxo contra banco real durante análise ou testes.
- Não foram encontrados mecanismos versionados de migrations como base consolidada do projeto.

## Arquitetura-alvo — recomendação, ainda não aprovada como desenho técnico final

Manter um monólito modular e banco compartilhado como ponto de partida de baixo custo. Só separar serviços ou bancos se métricas, requisitos contratuais, segurança ou operação demonstrarem necessidade. A escolha de MySQL compartilhado é uma recomendação, não uma decisão de infraestrutura definitiva.

O desenho de destino deve separar:

1. **Identidade e acesso:** identidade global de usuário, organização, membership ativo e papéis por organização.
2. **Operação:** condutores, monitores, veículos, responsáveis, alunos, escolas, rotas recorrentes, ocorrências, viagens e eventos.
3. **Finanças:** mensalidades e despesas pertencentes ao contexto operacional correto.
4. **Comercial:** planos, assinaturas, módulos contratados, entitlements e quotas.
5. **Plataforma:** notificações, tarefas agendadas, auditoria, arquivos privados, observabilidade e, posteriormente, localização/realtime.

Organização e identidade de responsável são dimensões distintas. Um responsável pode ter identidade global, mas só recebe acesso a um aluno por vínculo autorizado e contextualizado à organização. Compartilhar uma escola não concede acesso aos alunos. A representação de tabelas, chaves, constraints e migração continua pendente de desenho e aprovação.

## Multi-tenancy e autorização

O servidor deve resolver a organização efetiva com base na sessão e em membership ativo. Cada operação deve validar papel, ação, ownership das entidades relacionadas e entitlement/quota quando forem implantados. IDs fornecidos pelo cliente não determinam o proprietário. As queries, jobs, exports e relacionamentos precisam respeitar o mesmo escopo. Consulte [`09-saas-blueprint.md`](09-saas-blueprint.md) e a skill `prote-multi-tenancy`.

## Evolução de rotas e viagens

Tratar rota recorrente como planejamento e viagem como execução datada, caso esse desenho seja aprovado. Modelar exceções, substituições, estados, eventos e encerramento antes de iniciar coleta de localização. O estado atual de itinerários não deve ser interpretado como uma entidade de viagem completa.

## Migrations e dados

Antes de alterações estruturais futuras: inventariar schema real e models, decidir ownership e estratégia de migração, criar migrations versionadas e reversíveis, testar com cópia sintética e definir backup/restore. Nenhum agente deve aplicar SQL ou migration sem autorização explícita.
