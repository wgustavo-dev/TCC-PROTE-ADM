# Agentes, skills e integrações de IA

## Configuração versionada

- `AGENTS.md` é a instrução comum e aponta para o contexto por tarefa.
- `.agents/skills/` contém as skills locais canônicas compartilhadas.
- `.opencode/agents/` contém definições OpenCode; `.opencode/opencode.json` mantém configuração mínima sem provider, MCP, plugin ou segredo.
- `.codex/agents/` contém custom agents Codex; `.codex/config.toml` limita concorrência de subagentes.
- `ai/workflows/` contém procedimentos para tarefas recorrentes.

Skills e agents são instruções versionadas, não integrações remotas. Cada colaborador precisa de uma versão compatível da ferramenta para carregá-los. Não assuma que um agente, skill, plugin ou MCP está ativo só porque há documentação.

## Integrações externas

Nenhum MCP ou plugin está configurado no repositório. Ter um remote Git configurado não equivale a uma integração de IA com GitHub.

Integrações possíveis, sujeitas a revisão/autorizações separadas:

- GitHub para issues/PRs/CI, se houver necessidade concreta;
- banco apenas em sandbox com usuário de leitura e dados sintéticos;
- documentação técnica para pesquisa versionada;
- monitoramento somente depois de política de mascaramento e retenção;
- testes E2E em ambiente local/sintético.

Não instalar, conectar contas, criar MCPs ou adicionar credenciais sem pedido explícito. Não enviar dados de menores, pessoais ou financeiros a serviços externos sem autorização e finalidade documentada.
