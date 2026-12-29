# Agentes especializados do PROTE

Os agentes implementados para OpenCode ficam em `.opencode/agents/`.

Os agentes implementados para Codex ficam em `.codex/agents/`.

Os agentes reutilizam, quando possível, agentes globais já instalados no ambiente. Esta pasta não duplica suas implementações originais.

Regras comuns:

- agentes de revisão são somente leitura;
- agentes de simplificação podem editar somente dentro da tarefa autorizada;
- Test Engineer não usa dados reais;
- Conversation Analyzer não altera arquivos automaticamente;
- todas as decisões devem apontar para `ai/context/` e ao código real.

## Portabilidade

O projeto fornece wrappers próprios suficientes para uso em máquinas sem ECC global. Consulte:

- `ai/agents/MANIFEST.md`;
- `ai/context/08-portability.md`.

Não use caminhos absolutos da máquina onde o projeto foi criado.
