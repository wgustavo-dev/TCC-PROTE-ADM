# Workflow — investigar bugs

## Participantes

1. Code Architect — fluxo e dependências.
2. Test Engineer — reprodução sintética.
3. Security Reviewer — impacto, se aplicável.

## Ordem

1. Ler contexto da funcionalidade.
2. Confirmar como reproduzir em ambiente local/sintético, sem tocar no banco de desenvolvimento compartilhado ou produção.
3. Criar teste que falhe pelo motivo correto.
4. Evidenciar entrada, estado, saída e stack, sem dados sensíveis.
5. Identificar causa raiz.
6. Não alterar a causa sem evidência.
7. Implementar correção mínima.
8. Validar regressão somente se o ambiente for seguro e autorizado; caso contrário, entregar reprodução e teste pendente.
