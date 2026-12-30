# Workflow — implementar funcionalidade

## Participantes

1. Code Architect — plano.
2. Test Engineer — RED antes da implementação.
3. Desenvolvimento principal — implementação mínima.
4. Security Reviewer — revisão.
5. Comment Analyzer — documentação afetada.

## Ordem

1. Ler requisitos e contexto central.
2. Confirmar dependências e estado atual.
3. Separar regra encontrada, decisão de produto, proposta técnica e pendência.
4. Confirmar runner e ambiente sem inicializar banco real.
5. Escrever teste sintético quando aplicável e confirmar RED.
6. Implementar menor mudança possível dentro do escopo pedido.
7. Validar GREEN; não afirmar resultado de comando que não foi executado.
8. Refatorar preservando comportamento e testes.
9. Executar build/lint/teste disponíveis quando apropriado e autorizado.
10. Revisar segurança e diff; entregar arquivos, verificações e pendências.
