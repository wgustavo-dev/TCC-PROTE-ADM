# Integrações de IA

Nenhuma integração desta seção está ativa ou autorizada.

## Integrações locais já disponíveis

- agentes globais OpenCode no diretório do usuário;
- skills ECC globais no diretório do usuário;
- plugin ECC global;
- AGENTS.md local a serem carregados pelo Codex/OpenCode.

## GitHub — Recomendado

**Finalidade:** issues, pull requests, CI e histórico.

**Benefícios:** rastreabilidade e revisão.

**Riscos:** acesso indevido a repositório e dados internos.

**Custo:** depende do plano já contratado.

**Permissões necessárias:** aprovar depois, preferencialmente escopo mínimo.

**Prioridade:** alta.

**Configuração:** não realizada nesta etapa.

## Banco de dados — Recomendado apenas em sandbox

**Finalidade:** inspeção de schema e diagnóstico de consultas.

**Riscos:** acesso a dados reais, alterações destrutivas e vazamento.

**Custo:** variável.

**Permissões necessárias:** usuário somente leitura em banco de desenvolvimento.

**Prioridade:** média.

**Configuração:** não realizada nesta etapa.

## Playwright — Recomendado

**Finalidade:** testes ponta a ponta em ambiente local ou sintético.

**Riscos:** dados reais, fluxo de autenticação e credenciais.

**Custo:** gratuito no projeto, dependências podem aumentar CI.

**Permissões necessárias:** ambiente isolado e contas sintéticas.

**Prioridade:** alta após configurar testes.

**Configuração:** não realizada nesta etapa.

## Context7 ou documentação técnica — Opcional

**Finalidade:** consulta atualizada de bibliotecas.

**Riscos:** envio de contexto a fornecedor externo.

**Custo:** depende do plano.

**Permissões necessárias:** aprovação de rede e dados enviados.

**Prioridade:** baixa/média.

**Configuração:** não realizada nesta etapa.

## Monitoramento — Recomendado no futuro

**Finalidade:** erros, latência e disponibilidade.

**Riscos:** PII em logs e trilhas.

**Custo:** plano gratuito pode existir.

**Permissões necessárias:** política de dados e mascaramento.

**Prioridade:** média após produção.

**Configuração:** não realizada nesta etapa.

## MCP no projeto

Não deve haver MCP ativo nesta etapa. Nenhum servidor, conta, segredo ou plugin fictício foi criado.
