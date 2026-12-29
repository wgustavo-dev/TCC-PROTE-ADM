# Workflow — revisar segurança

## Participantes

1. Security Reviewer — análise principal.
2. Code Architect — impacto arquitetural.
3. Test Engineer — testes negativos.
4. Skill `prote-multi-tenancy`.

## Ordem

1. Ler contexto de segurança e LGPD.
2. Confirmar alcance da alteração.
3. Verificar autenticação e autorização.
4. Verificar isolamento por condutor/tenant.
5. Revisar SQL, inputs, uploads, logs e secrets.
6. Revisar dados pessoais e menores.
7. Não acessar produção.
8. Classificar achados por severidade.
9. Sugestão de correção e testes.
