# ADR-014: Schema único com `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Data:** 2022-05-20
- **Data sustentada por:** ata da reunião de multi-tenancy de 2022-05-20 (`contexto/atas/2022-05-20-reuniao-tenancy.md`); implementação entre `396964c` (2022-06-07) e `827b1b7` (2022-06-28)
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira
- **Relações:** supersedes [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md); depends on [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)

## Contexto e problema

No deploy de 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar pelos 380 schemas, e as clínicas ainda não migradas ficaram com erro 500 (postmortem). Uma das ações do postmortem foi "avaliar o modelo de multi-tenancy". A reunião de 2022-05-20 partiu de dois problemas: o tempo de migration cresce com o número de clínicas (380, com previsão de passar de 600 até o fim de 2023) e o deploy tem um estado misto, com parte das clínicas no schema novo e parte no antigo.

## Opções consideradas

1. (a) Manter o schema por clínica, rodando as migrations em paralelo por schema.
2. (b) Um banco por clínica.
3. (c) Schema único com Row Level Security (RLS) do Postgres.
4. (d) Schema único com coluna `tenant_id` e escopo global na aplicação.

## Decisão

Opção (d). Todas as tabelas da clínica ganham `tenant_id`; a trait `BelongsToTenant` aplica um escopo global que filtra por `tenant_id` e preenche o campo na criação; um middleware identifica a clínica do usuário logado (ou do token, na API) e guarda o tenant da requisição; os jobs carregam o tenant; o `tenants:migrate` deixa de existir e volta a ser o `php artisan migrate` normal. A migration passa a rodar uma vez só, e o deploy deixa de ter estado misto.

- (a) descartada: só reduz o tempo (de 5h30 para cerca de 50 min no protótipo); o tempo continua crescendo, o estado misto continua e o paralelismo é limitado pela carga do banco.
- (b) descartada: piora a migração (380 bancos) e complica custo e conexões, num RDS cujo limite de conexões já preocupava.
- (c) descartada: conflita com o pool de conexões (risco de uma requisição herdar a variável de sessão da anterior) e ninguém do time domina RLS; pode ser revisitada no futuro.

A ata impôs uma condição: a unificação só começaria com a criptografia por campo pedida pela DPO em produção ([ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). A migração de produção foi feita numa janela de sábado e concluída em 2022-06-27, com contagens batendo em todas as tabelas (Slack).

## Consequências

### Positivas

- Uma migration por deploy, independentemente do número de clínicas, e sem estado misto.
- Testes de isolamento entre clínicas na suíte (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`), como pediram a DPO e a ata.
- Menos conexões e metadados no banco, efeito colateral citado pelo Thiago (ver divergência).

### Negativas

- O isolamento passa a depender da aplicação: uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode trazer dados de outra clínica. A mitigação combinada foi revisão obrigatória desses usos e testes de isolamento.
- A separação física deixa de existir, o que aumenta o peso dos dados sensíveis em texto claro (mitigado pela [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- A reescrita do `lembretes:enfileirar` na unificação passou a comparar horários com o `now()` do Postgres em UTC; os lembretes saíram 3 horas adiantados até o hotfix de 2022-11-08 (`81c9949`), que calcula o "agora" no fuso de cada clínica (Slack #geral).
- No primeiro corte (`827b1b7`), a API identificava a clínica por um cabeçalho (`IdentificarTenantPorCabecalho`), diferente do que a ata previa ("do token, na API"). Em `9356b12` (2022-07-12) a clínica passou a vir do dono do token.

## Divergências entre as fontes

- **Motivo da unificação.** Em 2023-10-17, no Slack #geral, Helena diz que "a unificação do banco foi pra economizar no RDS", e Thiago confirma que a conta caiu. A ata de 2022-05-20 diz o contrário: a instância de RDS menor foi um "efeito colateral bem-vindo", que "não foi motivo da escolha", e Rafael pediu para não vender a mudança internamente como economia, "porque o motivo é o deploy". Esta ADR adota a ata: ela foi escrita na reunião em que a decisão foi tomada, registra as opções e os motivos, e bate com o postmortem que pediu a reavaliação. A conversa de 2023 é de memória, um ano e meio depois, e a confirmação do Thiago é sobre a conta ter caído, não sobre o motivo.
- **Identificação da clínica na API.** O código de `827b1b7` usava cabeçalho; a ata previa o token. Esta ADR adota a ata e o estado de `9356b12`, que é o que está no HEAD.

## Needs Input

- Needs Input: por que o primeiro corte da API usou cabeçalho e não o token, e se isso chegou a produção. O commit `9356b12` é um `fix` sem descrição e não há rastro sobre ele.

## Evidências

- Commits: `396964c` (2022-06-07, escopo global de tenant), `e75b0d0` (2022-06-08, middleware `IdentificarTenant`), `08fab1a` (2022-06-09, tabelas da clínica no `public` com `tenant_id`), `f60eb60` (2022-06-14, comando para copiar os dados dos schemas), `f61f605` (2022-06-21, testes de isolamento), `827b1b7` (2022-06-28, remove o schema por clínica), `9356b12` (2022-07-12, tenant pelo dono do token), `81c9949` (2022-11-08, hotfix dos lembretes adiantados).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`, `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`, `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md`; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md` (2022-04-12 e 2022-06-27); `contexto/slack/geral.md` (2022-11-08 e 2023-10-17).
