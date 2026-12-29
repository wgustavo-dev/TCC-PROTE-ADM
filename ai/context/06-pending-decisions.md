# Decisões pendentes

Nenhuma pendência desta lista está confirmada como decisão.

## Produto

- módulos do MVP comercial;
- público prioritário;
- portais disponíveis;
- planos e limites;
- modelo de cobrança;
- política de onboarding;
- funcionalidade de rastreamento;
- suporte a empresas com múltiplos condutores.

## Arquitetura

- entidade Organization/Tenant;
- separação entre Condutor, Monitor e Usuário;
- fonte principal de autenticação;
- duração e armazenamento seguro do JWT;
- migrations TypeORM ou SQL versionado;
- persistência de rota, viagem e rastreamento;
- frontend único ou separação entre administrativo e responsável;
- migração do frontend HTML/JS para framework.

## Banco

- estratégia para dados existentes;
- coluna/índice de tenant;
- política de histórico;
- rotinas de renovação mensal;
- chaves estrangeiras faltantes;
- retenção e arquivamento.

## Segurança e LGPD

- base legal por operação;
- responsável pelo tratamento;
- regras de retenção;
- procedimento de exclusão;
- governança de uploads;
- política de logs;
- fornecedor de email e credenciais;
- plano de incidentes;
- política de backups;
- consentimento dos responsáveis.

## IA e automação

- codex instalado localmente;
- políticas de MCP;
- provedores permitidos;
- integração GitHub;
- integração com banco;
- integração de monitoramento;
- regras para envio de dados a serviços externos;
- aprovação de dependências e plugins.
