# ADR-004: Lembretes enviados de forma síncrona por um comando agendado no cron

- **Status:** Superseded
- **Data:** 2019-06-03
- **Data sustentada por:** mensagens de 2019-06-03 no `contexto/slack/arquitetura.md`; commit `2187466` (2019-06-04)
- **Decisores:** Juliana Prado e Rafael Lima
- **Relações:** superseded by [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

O lembrete de consulta por e-mail fazia parte do escopo do MVP, e o kickoff já previa "comando agendado no cron". Em junho de 2019 o sistema atendia três clínicas.

## Opções consideradas

1. Um comando (`lembretes:enviar`) agendado a cada 10 minutos, que busca os atendimentos das próximas 24 horas e envia cada e-mail na hora, pelo SMTP.
2. Needs Input: as fontes não registram outra opção avaliada (envio assíncrono, fila) na época.

## Decisão

Opção 1, explicitamente provisória: "por enquanto síncrono mesmo, são 3 clínicas" (Rafael, 2019-06-03). O comando passa por todas as clínicas, envia o e-mail de forma síncrona e grava `lembrete_enviado_em`. O cron do servidor chama o `schedule:run` a cada minuto.

## Consequências

### Positivas

- Implementação mínima para o MVP: um comando, um e-mail e uma coluna de controle. Com três clínicas o comando rodava em cerca de 20 segundos (Slack, 2020-02-11).

### Negativas

- O tempo do comando cresce com o número de clínicas e com a lentidão do SMTP (uma conexão por e-mail). Em 2020-02-10 ele levou 14 minutos; como o cron dispara a cada 10, duas execuções pegaram os mesmos agendamentos e pacientes receberam o lembrete duas ou três vezes (Slack, 2020-02-11). Isso levou à [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md).

## Needs Input

- Needs Input: se alguma alternativa ao envio síncrono foi considerada em 2019. As fontes só registram a decisão e o "por enquanto".

## Evidências

- Commits: `2187466` (2019-06-04, lembrete de consulta por e-mail), `d79772d` (2020-02-17, `lembretes:enviar` vira `lembretes:enfileirar`).
- Arquivos: `app/Console/Commands/EnviarLembretes.php` (removido em `d79772d`), `app/Console/Kernel.php`, `database/migrations/2019_06_04_151000_add_lembrete_enviado_em_to_agendamentos_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2019-06-03 e 2020-02-11); `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2); `docs/ARQUITETURA.md` (seção "Lembretes").
