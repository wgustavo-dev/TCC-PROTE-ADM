# Workflow — revisar segurança

## Participantes

1. Security Reviewer — análise principal.
2. Code Architect — impacto arquitetural.
3. Test Engineer — testes negativos.
4. Skill `prote-multi-tenancy`.

## Ordem

1. Ler contexto de segurança/LGPD e blueprint SaaS se o escopo envolver multi-tenancy.
2. Confirmar alcance da alteração.
3. Verificar autenticação e autorização.
4. Verificar isolamento por condutor/tenant.
5. Revisar SQL, inputs, uploads, logs e secrets.
6. Revisar dados pessoais e menores.
7. Limitar-se à revisão estática, salvo autorização específica para teste ativo em ambiente isolado.
8. Não acessar produção nem imprimir valores de segredo/dados pessoais.
9. Classificar achados por severidade e distinguir confirmado de hipótese.
10. Sugerir correção mínima e testes negativos sem editar automaticamente.
