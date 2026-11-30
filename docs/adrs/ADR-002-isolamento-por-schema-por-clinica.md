# ADR-002: Isolamento dos dados com um schema do PostgreSQL por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Data sustentada por:** ata do kickoff técnico de 2019-04-02 (`contexto/atas/2019-04-02-kickoff-tecnico.md`); implementação entre `3b304c1` (2019-05-06) e `47031f4` (2019-05-17)
- **Decisores:** Rafael Lima (CTO), Juliana Prado e Helena Duarte (CEO), a partir da orientação do advogado da empresa
- **Relações:** superseded by [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)

## Contexto e problema

O sistema guardaria dados de saúde de pacientes de várias clínicas, que a LGPD trata como dados sensíveis. O advogado da empresa recomendou que os dados de cada clínica ficassem isolados "da forma mais forte que for viável", para que um erro de programação não expusesse pacientes de uma clínica para outra.

## Opções consideradas

1. Um schema por clínica no mesmo banco PostgreSQL (`clinica_<slug>`), todos com as mesmas tabelas.
2. Banco único com uma coluna `clinica_id` em cada tabela, filtrando por ela nas consultas.

## Decisão

Opção 1. A aplicação identifica a clínica pelo usuário logado e aponta a conexão para o schema certo em cada requisição. A opção 2 foi descartada pelo risco de vazamento: bastaria uma consulta sem o filtro para mostrar dados de outra clínica, enquanto com schemas separados uma consulta esquecida não enxerga outra clínica.

Implementação: o schema `public` ficou com `tenants` e `users`; as tabelas da clínica foram para `database/migrations/tenant`; o middleware `DefinirSchemaTenant` troca o `search_path` para `clinica_<slug>, public`; o comando `tenants:migrate` aplica as migrations em todos os schemas e o `tenants:criar` cria clínica, schema e admin.

## Consequências

### Positivas

- Isolamento físico por clínica: uma consulta sem filtro não alcança outra clínica, que era o objetivo pedido pelo advogado.

### Negativas

- A ata já previa o custo: era preciso um jeito de migrar todos os schemas e de criar o schema de cada clínica nova.
- Toda migration de tabela da clínica precisava ir para a pasta `tenant`; se fosse para a pasta normal, a tabela era criada só no `public` e a tela quebrava (`docs/ARQUITETURA.md`).
- O tempo de migration cresceu com o número de clínicas. Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com erro 500 nas clínicas ainda não migradas e lembretes atrasados ou perdidos (postmortem). Esse incidente motivou a revisão que levou à [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md).
- Recursos que não pertenciam a uma clínica geravam dúvida sobre onde ficar: a tabela de fila (Slack, 2020-02-12) e a tabela de tokens da API (Slack, 2021-02-18).

## Evidências

- Commits: `3b304c1` (2019-05-06, model `Tenant` e `GerenciadorSchemas`), `7a4da6a` (2019-05-08, migrations da clínica separadas e `search_path` no middleware), `797ec44` (2019-05-10, `tenants:migrate`), `47031f4` (2019-05-17, `tenants:criar`), `827b1b7` (2022-06-28, remoção do schema por clínica).
- Arquivos: `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php`, `app/Console/Commands/TenantsMigrate.php`, `app/Console/Commands/CriarTenant.php` (todos removidos em `827b1b7`), `database/migrations/2019_05_06_140000_create_tenants_table.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3, "Dados das clínicas e LGPD"); `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas"); `contexto/slack/arquitetura.md` (2019-05-14, `search_path` testado com dois schemas); `docs/postmortems/2022-04-12-deploy-travado.md`.
