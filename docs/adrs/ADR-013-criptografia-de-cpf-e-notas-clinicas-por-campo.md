# ADR-013: Criptografia por campo do CPF e das notas clínicas, com hash com chave para buscar CPF

- **Status:** Accepted
- **Data:** 2022-05-03
- **Data sustentada por:** e-mail da DPO de 2022-05-03 e resposta do Rafael de 2022-05-04 (`contexto/emails/2022-05-03-dpo-criptografia.md`); commits `1be1d22` (2022-05-10) e `98ff77d` (2022-05-12)
- **Decisores:** Rafael Lima, a partir da orientação de Paula Mendes (DPO, consultoria externa)
- **Relações:** nenhuma

## Contexto e problema

Depois do incidente de 2022-04-12, o time avaliava deixar o schema por clínica ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)) e guardar os dados de todas as clínicas juntos. A DPO foi consultada: a unificação não é proibida pela LGPD, mas perde a proteção que vinha "de graça" da separação. A recepção busca paciente por CPF o tempo todo, então a solução não podia impedir essa busca.

## Opções consideradas

1. Confiar na criptografia em repouso do banco gerenciado (já ativa no RDS).
2. Criptografar `cpf` e `notas_clinicas` na aplicação, campo a campo, e guardar ao lado do CPF um hash com chave própria para a busca.
3. Unificar primeiro e criptografar depois.

## Decisão

Opção 2. A criptografia em repouso protege contra levarem o disco ou um backup, mas não contra o acesso pela aplicação nem contra uma consulta mal escrita que traga registros de outra clínica (opção 1 descartada pela DPO). A DPO também não recomendou fazer as duas coisas ao mesmo tempo nem "criptografar depois" (opção 3 descartada): a unificação só começaria com a criptografia em produção e os dados existentes convertidos. Rafael respondeu em 2022-05-04 que fariam a criptografia "antes de qualquer unificação", com o hash para a busca.

Implementação: cast `encrypted` do Laravel em `pacientes.cpf` e `agendamentos.notas_clinicas`; coluna `cpf_hash` com HMAC-SHA256 do CPF e uma chave própria (`CPF_HASH_KEY`, separada da chave de criptografia); comando `pacientes:criptografar` para converter os dados existentes.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado; só a aplicação, com a chave, lê o conteúdo.
- A busca exata por CPF continua funcionando pelo `cpf_hash`.
- Foi a condição que permitiu a unificação da [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (ata de 2022-05-20: casts e `cpf_hash` em produção desde 17/05).

### Negativas

- O CPF e as notas não podem ser filtrados nem ordenados no banco; a busca por CPF só funciona com o número completo.
- Duas chaves para guardar e proteger; perder a chave de criptografia torna os dados ilegíveis.
- Rotinas que leem o banco sem a aplicação (SQL direto, `DB::table`) veem o valor cifrado.

## Needs Input

- Needs Input: onde as chaves de produção (`APP_KEY` e `CPF_HASH_KEY`) são guardadas e se há rotação. As fontes só dizem que a chave do hash deve ficar "separada do banco".
- Needs Input: se o RIPD foi de fato atualizado e se o acesso direto ao banco de produção foi restringido, como a DPO recomendou.

## Evidências

- Commits: `1be1d22` (2022-05-10, criptografia de CPF e notas clínicas), `98ff77d` (2022-05-12, busca de paciente por CPF com hash), `1896d92` (2022-05-17, comando para criptografar os dados existentes), `0b019de` (2022-05-24, testes de criptografia e do hash).
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`, `tests/Feature/CriptografiaTest.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração").
