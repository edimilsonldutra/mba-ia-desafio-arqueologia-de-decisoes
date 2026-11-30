# ADR-008: API REST para o app do paciente, com a versão na URL (`/api/v1`)

- **Status:** Accepted
- **Data:** 2021-02-17
- **Data sustentada por:** discussão de 2021-02-17 no `contexto/slack/arquitetura.md`; commits `c1f87bc` (2021-03-09), `5d1b376` (2021-03-11) e `b267361` (2021-03-17)
- **Decisores:** Rafael Lima e Beatriz Nogueira, com Marcos Teixeira e Juliana Prado
- **Relações:** relates to [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto e problema

Em fevereiro de 2021 foi fechado o escopo do app do paciente: ver horários livres, marcar, ver os agendamentos e cancelar. Até então tudo era Blade, sem API. A API ficaria no mesmo monólito, em `routes/api.php` ([ADR-001](ADR-001-monolito-laravel-com-blade.md)). Um app publicado em loja não pode forçar atualização, e há pacientes que ficam meses com a versão antiga instalada.

## Opções consideradas

1. REST com a versão no caminho da URL (`/api/v1/...`).
2. REST com a versão num cabeçalho — proposta do Marcos, considerada "mais correta".
3. API GraphQL — plano registrado em 2019 no `docs/ARQUITETURA.md`, não discutido em 2021 (ver divergência).

## Decisão

Opção 1. A regra é não quebrar contrato: se mudar muito, vira `/api/v2` e a `v1` continua viva até os pacientes atualizarem (Beatriz). A versão na URL foi preferida à do cabeçalho por ser mais fácil de enxergar no log e de rotear, e porque no app é só a URL base; Rafael fechou com "vai de URL. simples".

## Consequências

### Positivas

- O contrato da `v1` se manteve: o app 3.0 continuou usando `/api/v1` e não precisou de `v2` (Slack, 2023-08-01); o upgrade para Laravel 10 não mudou nada para fora (2023-07-05).
- Rotas e logs mostram a versão diretamente.

### Negativas

- Qualquer mudança incompatível exige manter duas versões em paralelo até a antiga sair de uso.
- A API divide o monólito com o painel: um deploy ruim afeta os dois, como no incidente de 2022-04-12 (erro 500 em `GET /api/v1/agendamentos`, postmortem).

## Divergências entre as fontes

O `docs/ARQUITETURA.md` (julho de 2019) previa "App do paciente em React Native, consumindo uma API GraphQL". A discussão de 2021 no Slack e o código (`routes/api.php`, controllers em `app/Http/Controllers/Api/V1`) mostram uma API REST. Esta ADR adota o Slack e o código, porque são posteriores, registram a decisão de fato e batem com o que está implementado; o documento de 2019 fica como um plano que não foi seguido.

## Needs Input

- Needs Input: por que o plano de GraphQL de 2019 foi abandonado. Ninguém o menciona na discussão de 2021.

## Evidências

- Commits: `c1f87bc` (2021-03-09, horários livres do profissional), `5d1b376` (2021-03-11, agendamentos do paciente), `b267361` (2021-03-17, cancelamento pelo app).
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/HorarioController.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Resources/AgendamentoResource.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17, 2021-03-24, 2023-07-05 e 2023-08-01); `docs/ARQUITETURA.md` (seção "Próximos passos").
