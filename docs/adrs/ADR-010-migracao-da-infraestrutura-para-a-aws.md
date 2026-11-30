# ADR-010: Migração da produção da VPS para serviços gerenciados na AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Data sustentada por:** mensagem de 2021-06-07 no `contexto/slack/arquitetura.md` (migração concluída); commits `69b2887` (2021-05-11), `cad4e26` (2021-06-08) e `d93c79b` (2021-06-15)
- **Decisores:** Needs Input (o anúncio é do Rafael Lima; não há registro de quem decidiu nem quando)
- **Relações:** supersedes [ADR-003](ADR-003-hospedagem-em-vps-unica.md)

## Contexto e problema

Até 2021 a produção rodava numa única VPS ([ADR-003](ADR-003-hospedagem-em-vps-unica.md)), com Postgres, aplicação, worker e Redis no mesmo servidor. Em 2021-06-07, Rafael registrou no Slack que a migração para a AWS tinha terminado: RDS, ElastiCache, aplicação e worker rodando lá, com a VPS sendo desligada em 30 de junho.

## Opções consideradas

1. Continuar na VPS.
2. Migrar para a AWS com serviços gerenciados: PostgreSQL no RDS, Redis no ElastiCache, aplicação em instâncias atrás de um balanceador e worker em contêiner.
3. Needs Input: as fontes não registram outras opções (outro provedor, VPS maior).

## Decisão

Opção 2. O histórico mostra a preparação e a limpeza: `69b2887` configura o `TrustProxies` para confiar no balanceador (`$proxies = '*'`), `cad4e26` remove o script de deploy, o crontab e a configuração do supervisor da VPS, e `d93c79b` coloca o scheduler num contêiner próprio. O postmortem de 2022 descreve o resultado: uma instância de RDS, duas instâncias da aplicação atrás de um balanceador, um contêiner de worker, ElastiCache para fila e sessões, Sentry e deploy por pipeline.

## Consequências

### Positivas

- Banco e Redis gerenciados, com criptografia de disco no banco (e-mail da DPO, 2022-05-03).
- Duas instâncias da aplicação atrás do balanceador (Slack, 2021-08-10), o que exigiu tirar o estado do disco local: anexos e sessões ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-no-redis.md)).
- Em 2020 a fila em SQS tinha sido descartada por o time não estar na AWS ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)); a fila continuou no Redis, agora no ElastiCache.

### Negativas

- Ao subir a segunda instância, anexos davam 404 e usuários eram deslogados, porque arquivos e sessões estavam no disco local de cada servidor (Slack, 2021-08-10). Foi preciso voltar para uma instância até resolver.
- A configuração de proxy confiável de `69b2887` foi desfeita no upgrade para Laravel 10 (`40d1dc9`, 2023-07-11), que voltou `$proxies` para vazio; no HEAD o middleware não confia em nenhum proxy. O efeito em produção não está nas fontes e foi registrado como risco no HLD.
- O limite de conexões do RDS virou preocupação e pesou contra a opção de um banco por clínica em 2022 (ata de 2022-05-20).

## Needs Input

- Needs Input: o motivo da migração. Nenhuma fonte explica por que sair da VPS em 2021. Em 2020-02-12, Rafael disse que não abriria conta na AWS só para ter fila e que "se um dia a gente for pra lá a gente revê", o que mostra que a ida para a AWS ainda não estava decidida, mas não diz o que mudou.
- Needs Input: as alternativas avaliadas e a data da decisão. O Slack só registra a migração já concluída.
- Needs Input: como a infraestrutura de produção é provisionada. Não há infraestrutura como código no repositório.

## Evidências

- Commits: `69b2887` (2021-05-11, configuração para rodar atrás do load balancer), `40d1dc9` (2023-07-11, upgrade que desfez o `$proxies = '*'`), `cad4e26` (2021-06-08, remove o script de deploy da VPS), `d93c79b` (2021-06-15, scheduler em contêiner próprio).
- Arquivos: `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido em `cad4e26`), `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md` (2020-02-12, 2021-06-07 e 2021-08-10); `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura"); `contexto/emails/2022-05-03-dpo-criptografia.md` (item 2).
