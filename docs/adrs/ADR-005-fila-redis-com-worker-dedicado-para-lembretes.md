# ADR-005: Fila no Redis com worker dedicado para os lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Data sustentada por:** discussão de 2020-02-12 no `contexto/slack/arquitetura.md`; commit `e4cf1d5` (2020-02-12)
- **Decisores:** Rafael Lima, Marcos Teixeira e Juliana Prado
- **Relações:** supersedes [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md); relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

O comando síncrono de lembretes ([ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md)) passou a levar mais tempo do que o intervalo do cron, e pacientes receberam lembretes duplicados. O `withoutOverlapping` resolveria a duplicação, mas não o tempo: a execução seguinte só seria pulada e os lembretes atrasariam (Juliana, 2020-02-11). A decisão foi tirar o envio de dentro do comando.

## Opções consideradas

1. Fila com o driver `database` do Laravel (só a tabela `jobs`).
2. Fila no Redis, com o worker num contêiner separado.
3. Fila no Amazon SQS.

## Decisão

Opção 2: Redis e um worker dedicado. O comando vira `lembretes:enfileirar`: só seleciona o que precisa sair e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`, separada da `default`. O `withoutOverlapping` entra junto, e um lock no cache por agendamento evita despachar o mesmo lembrete duas vezes.

- `database` foi descartada: o worker faria polling e lock na tabela `jobs` o tempo todo, pesando num Postgres que já ficava apertado na VPS, e havia a dúvida de em qual schema a tabela ficaria (Rafael).
- SQS foi descartada porque o time não estava na AWS e não abriria uma conta só para ter fila (Rafael: "se um dia a gente for pra lá a gente revê").
- Redis foi aceito por ser leve (Juliana).

## Consequências

### Positivas

- O `lembretes:enfileirar` passou a rodar em 3 segundos, e não houve mais reclamação de duplicado (Slack, 2020-02-17 e 2020-02-18).
- No incidente de 2022-04-12, os jobs ficaram no Redis e puderam ser reprocessados (postmortem).
- O Redis passou a ser reaproveitado para as sessões ([ADR-012](ADR-012-sessoes-no-redis.md)).

### Negativas

- Mais um componente para operar (Redis e o processo do worker, com supervisor reiniciando se cair).
- A configuração de tempos ficou sensível. Em 2024-03-11 o job tinha timeout de 120 s e o worker o default de 60 s; o worker matava o job, ele voltava para a fila e às vezes o SMS já tinha saído. Foi corrigido em `83763e2` (job com 30 s, 3 tentativas e backoff; worker com `--tries=3 --timeout=60`; `retry_after` de 90).

## Evidências

- Commits: `e4cf1d5` (2020-02-12, Redis e worker no docker-compose), `2fb26b9` (2020-02-13, job de envio do lembrete), `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`), `8142e75` (2020-02-27, evita lembrete duplicado na fila), `83763e2` (2024-03-12, timeout, tries e backoff).
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `config/queue.php`, `docker-compose.yml` (serviços `redis` e `worker`).
- Rastros: `contexto/slack/arquitetura.md` (2020-02-11 a 2020-02-18 e 2024-03-12); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "O que funcionou").
