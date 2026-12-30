# Workflow — analisar nova funcionalidade

## Objetivos

Entender requisito, dependências, impactos e riscos antes de alterar código.

## Participantes

1. Code Architect — avaliação técnica.
2. Security Reviewer — riscos de dados e autorização.
3. Test Engineer — estratégia de regressão.
4. Skill `prote-domain`.

## Ordem

1. Ler `AGENTS.md` e contexto central relevante.
2. Separar encontrado no código, decisão de produto da equipe, proposta técnica e pendência.
3. Mapear entidades e fluxos atuais.
4. Identificar dependências frontend/backend/banco.
5. Verificar autorização e ownership atual; avaliar tenant futuro pelo blueprint sem presumir implementação.
6. Identificar riscos LGPD.
7. Definir testes mínimos.
8. Entregar análise sem editar arquivos, com evidências e decisões necessárias antes da implementação.
