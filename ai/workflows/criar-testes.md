# Workflow — criar testes

## Participantes

1. Test Engineer — matriz e implementação.
2. Code Architect — caminhos e dependências.
3. Security Reviewer — cenários negativos.
4. Skill `prote-testing`.

## Ordem

1. Confirmar runner disponível.
2. Identificar user journey ou bug reproduzível.
3. Propor casos unitários, integração e E2E adequados ao runner; não criar camada de teste sem confirmar como roda.
4. Usar dados sintéticos.
5. Validar RED.
6. Implementar somente teste autorizado; não alterar código funcional como efeito colateral do pedido de testes.
7. Executar em ambiente local/sintético só com autorização do solicitante e confirmar que setup não toca banco compartilhado.
8. Reportar testes executados, cobertura observada e lacunas; não alegar GREEN sem executar.
9. Não acessar banco ou produção reais.
