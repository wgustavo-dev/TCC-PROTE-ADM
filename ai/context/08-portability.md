# Portabilidade do ambiente de IA

## Estrutura compartilhada

- `AGENTS.md`: regras de projeto e mapa para o contexto.
- `ai/context/`: fonte versionada do produto atual e do SaaS futuro.
- `ai/workflows/`: sequência recomendada por tipo de tarefa.
- `.agents/skills/<id>/SKILL.md`: skills locais em formato Agent Skills.
- `.opencode/agents/<id>.md`: agentes OpenCode em Markdown com frontmatter.
- `.codex/agents/<id>.toml`: custom agents Codex independentes.

OpenCode descobre skills em `.agents/skills` e agentes em `.opencode/agents`; não é necessário copiar as skills para `.opencode/skills` nem manter uma configuração extra de paths. Codex usa `.agents/skills` para skills locais e `.codex/agents` para custom agents, quando a versão/client as suporta.

## Compatibilidade e limites

- Compartilhar o mesmo conteúdo de skill não torna o formato de agent intercambiável. Não copiar frontmatter OpenCode para TOML Codex ou o inverso.
- Descrições devem explicar quando usar cada skill/agente; IDs de skills devem ser nomes de diretório únicos, minúsculos e em kebab-case.
- Codex custom agents herdam permissões do agente principal; instruções no TOML não são uma sandbox. Configurações de recurso só reduzem capacidades quando suportadas pelo cliente.
- OpenCode aplica permissões por agente, mas permissões configuradas pelo usuário/organização podem prevalecer. Texto de prompt não substitui controles de ferramenta.
- Não referenciar caminhos absolutos da máquina do autor nem presumir ferramentas, modelos, plugins, MCPs ou skills globais.

## Documentação oficial consultada

Verificação estática das convenções em 2026-12-29:

- [OpenCode configuration](https://opencode.ai/docs/config/)
- [OpenCode agents and permissions](https://opencode.ai/docs/agents/)
- [OpenCode skills](https://opencode.ai/docs/skills/)
- [Codex custom agents/subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Codex configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)

Esses formatos evoluem. Confira as páginas antes de adicionar chaves, mudar permissões ou declarar suporte a um cliente.

## Fonte e mudanças

As skills deste projeto devem ser autossuficientes e apontar para o contexto central. Se uma futura skill incorporar material de terceiro, registrar origem, licença e alterações antes de versionar. Não dizer que um agente foi testado em runtime quando houve apenas validação estática de arquivo.
