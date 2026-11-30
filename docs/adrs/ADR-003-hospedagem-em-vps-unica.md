# ADR-003: Produção numa única VPS com deploy por script

- **Status:** Superseded
- **Data:** 2019-04-02
- **Data sustentada por:** ata do kickoff técnico de 2019-04-02 (`contexto/atas/2019-04-02-kickoff-tecnico.md`); script de deploy no commit `48fa4b5` (2019-06-25)
- **Decisores:** Rafael Lima (CTO)
- **Relações:** superseded by [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)

## Contexto e problema

O MVP precisava de um ambiente de produção para três clínicas em três meses, com um time de duas pessoas desenvolvendo.

## Opções consideradas

1. Uma VPS contratada pelo CTO, com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor, e deploy por script.
2. Needs Input: as fontes não registram nenhuma outra opção avaliada (nuvem gerenciada, PaaS ou outro provedor).

## Decisão

Opção 1. A ata registra só o que foi decidido: "uma VPS contratada pelo Rafael; ele cuida do servidor e dos backups", com e-mail pelo SMTP do provedor da VPS "por enquanto". O `docs/ARQUITETURA.md` descreve o resultado: tudo no mesmo servidor, backup diário do banco pelo provedor e deploy com `scripts/deploy.sh`. O commit `48fa4b5` adiciona `scripts/deploy.sh` e `scripts/crontab`.

## Consequências

### Positivas

- Ambiente simples, operado por uma pessoa, suficiente para o MVP entrar no ar em julho de 2019.

### Negativas

- Recursos compartilhados no mesmo servidor: em 2020-02 o SMTP da VPS ficava lento à tarde e o Postgres "já fica apertado na VPS de tarde", o que pesou na escolha da fila ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).
- Operação manual: em 2020-05-06 o disco chegou a 85% por dumps antigos de backup e foi limpo à mão (Slack #arquitetura).
- A fila em SQS foi descartada em 2020 porque o time "nem tá na aws" (Slack, 2020-02-12): a hospedagem limitava as opções de infraestrutura.

## Needs Input

- Needs Input: por que uma VPS e não outra forma de hospedagem. A ata só registra a decisão, sem motivo nem alternativas.
- Needs Input: qual provedor e qual configuração da VPS; nenhuma fonte informa.

## Evidências

- Commits: `48fa4b5` (2019-06-25, script de deploy na VPS), `e4cf1d5` (2020-02-12, Redis e worker incluídos no deploy da VPS), `cad4e26` (2021-06-08, remoção do script de deploy da VPS).
- Arquivos: `scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf` (removidos em `cad4e26`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Outros pontos de stack"); `docs/ARQUITETURA.md` (seção "Infraestrutura"); `contexto/slack/arquitetura.md` (2020-02-11, 2020-02-12 e 2020-05-06).
