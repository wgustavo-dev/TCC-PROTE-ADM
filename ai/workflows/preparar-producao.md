# Workflow — preparar alteração para produção

## Participantes

1. Security Reviewer — revisão final.
2. Test Engineer — testes e regressão.
3. Code Architect — riscos arquiteturais.
4. Comment Analyzer — documentação afetada.

## Ordem

1. Confirmar alvo e autorização.
2. Revisar arquivos alterados e diff.
3. Verificar secrets, logs e dados pessoais.
4. Executar build e testes locais disponíveis somente em ambiente apropriado e autorizado; verificar scripts de inicialização do banco.
5. Verificar migrations separadamente e somente com autorização.
6. Identificar rollback sem operações destrutivas.
7. Separar validação local de aceitação no ambiente real.
8. Reportar READY ou NOT READY com evidências.

Não faça deploy nem execute migrations em produção sem autorização explícita.
