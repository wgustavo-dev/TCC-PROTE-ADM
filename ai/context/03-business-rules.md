# Regras de negócio e acesso

## Encontrado no código atual

- Papéis JWT existentes: `CONDUTOR` e `MONITOR`.
- Monitor é associado a condutor; alguns serviços de itinerário resolvem o condutor associado a partir da identidade autenticada.
- Há relações de aluno com responsável e escola; vínculos diretos por condutor existem em parte do domínio, com nulabilidade/uso que varia por fluxo.
- Presença e mensalidade se relacionam com aluno. A propriedade por condutor deve ser verificada em cada query e serviço.
- Não há tenant nem papéis por organização implementados.

## Direção de produto consolidada pela equipe

- Organização será a unidade que contrata e administra o transporte e poderá ter vários condutores.
- Condutores e outros membros terão permissões apropriadas ao trabalho e à organização.
- Monitor não deve criar cadastros de aluno ou responsável. A direção registrada permite ao monitor consultar dados operacionais e registrar ações como presença, embarque/desembarque e avisos conforme autorização.
- Responsável terá identidade global no produto, mas o acesso aos dados será dado por vínculo autorizado com aluno e organização. Compartilhar nome, telefone ou escola nunca basta para conceder acesso.
- Escola não recebe acesso automático a alunos. Filiais não são prioridade inicial.
- Escola não tem papel de acesso implementado; não crie login de escola por inferência.

Essas são regras-alvo de produto; não descrevem a API atual. A API hoje aceita `MONITOR` nas rotas de criação, edição e exclusão de alunos e responsáveis. Isso é uma lacuna a resolver antes do SaaS, sem alterar essas rotas como parte desta documentação.

## Modelo de autorização futuro — proposta

Separar quatro perguntas:

- **Papel/permissão:** quais ações a pessoa pode executar?
- **Membership:** a pessoa pertence à organização e está ativa?
- **Entitlement:** a organização contratou o recurso?
- **Quota:** a organização ainda está dentro do limite?

Uma ação só deve ser aceita depois de validar identidade, membership, papel, ownership das entidades envolvidas e, quando aplicável, entitlement/quota. O frontend pode ocultar ações, mas a API é a autoridade.

## Vocabulário a preservar

- **Responsável global:** identidade da pessoa responsável, que pode se relacionar com mais de uma organização.
- **Vínculo responsável–aluno–organização:** autorização contextual de acompanhamento; não é inferida por dados de contato.
- **Rota recorrente:** plano operacional repetido.
- **Viagem:** execução em uma data/turno, com estados e eventos próprios; ainda precisa de definição de produto.
- **Entitlement:** direito de usar uma funcionalidade contratado pela organização.
- **Quota:** quantidade máxima permitida pelo plano.

Não invente transições de viagem, regras de transferência de aluno, visibilidade financeira ou exceções de permissão. Consulte [`06-pending-decisions.md`](06-pending-decisions.md).
