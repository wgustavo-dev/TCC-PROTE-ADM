# Regras de negócio

## Regras confirmadas pela documentação ou código

- O modelo atual é orientado por um condutor.
- Monitor pertence a um condutor.
- Alunos têm responsável obrigatório.
- Alunos têm escola obrigatória.
- Presença está vinculada a aluno.
- Mensalidade está vinculada a aluno.
- Documento está vinculado a condutor.
- Despesas não possuem chave estrangeira confirmada na documentação atual.
- Condutores e monitores possuem exclusão lógica.

## Regras encontradas no código

- `CONDUTOR` e `MONITOR` são os papéis JWT existentes.
- O monitor não escolhe manualmente o condutor vinculado em operações de itinerário; o sistema resolve pelo registro autenticado.
- Orçamento possui nome do responsável e pode estar vinculado ao condutor.
- Aluno possui turno, trajeto, embarque, desembarque e vínculo escolar.
- Rotina automática verifica documentos, mensalidades, orçamentos, alunos e presenças.

## Fluxos pendentes ou já planejados

- Separar orçamento por nome de responsável e nome de aluno.
- Ao aprovar orçamento, exigir valor da mensalidade e criar responsável/aluno/mensalidade inicial.
- Gerar mensalidades no início de novos meses sem apagar histórico.
- Permitir consulta de mensalidades passadas e atuais.

Esses fluxos estão descritos no README como planejados ou parcialmente inconsistentes no estado atual. Não devem ser presumidos como concluídos sem evidência adicional.

## Permissões — Confirmada parcialmente

- Existem dois papéis: condutor e monitor.
- Condutor possui controle administrativo.
- Monitor possui acesso limitado baseado em permissões já exibidas no frontend.

Regras granulares dos módulos não estão centralizadas em um modelo completo de RBAC.

## Proposta futura

- usuários independentes;
- organizações;
- memberships;
- roles globais e por organização;
- permissões por recurso e ação;
- planos e limites;
- responsável como usuário;
- rastreamento e operações de viagem.

Todas estas regras são propostas e pendentes de detalhamento.
