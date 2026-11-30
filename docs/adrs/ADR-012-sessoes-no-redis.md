# ADR-012: Sessões do painel no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Data sustentada por:** discussão de 2021-08-10 no `contexto/slack/arquitetura.md`; commit `4e96d46` (2021-08-17)
- **Decisores:** Rafael Lima, com Thiago Fonseca
- **Relações:** depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md); relates to [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md); relates to [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)

## Contexto e problema

A sessão do painel era a padrão do Laravel, em arquivo (`storage/framework/sessions`). Com a segunda instância atrás do balanceador ([ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)), usuários eram deslogados "do nada" quando a requisição trocava de instância (Thiago e Juliana, Slack, 2021-08-10).

## Opções consideradas

1. Voltar para uma instância só — paliativo usado no mesmo dia.
2. Sessão no Redis, usando a conexão que já existia no ElastiCache.
3. Needs Input: as fontes não registram outras opções (sessão no banco, afinidade de sessão no balanceador).

## Decisão

Opção 2, "no mesmo movimento" da ida dos anexos para o S3 ([ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md)): "sessão é só SESSION_DRIVER=redis, usa a conexão que já existe" (Rafael). O Redis já existia por causa da fila ([ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)).

## Consequências

### Positivas

- A sessão fica compartilhada entre as instâncias, e as duas voltaram ao balanceador sem deslogar ninguém (2021-08-18).
- Nenhum componente novo: a mesma conexão Redis atende fila, cache e sessão.

### Negativas

- O Redis passa a ser dependência do login no painel, além da fila: se ele cair, o painel e a fila param juntos.

## Needs Input

- Needs Input: se outras formas de sessão compartilhada foram avaliadas antes do Redis.

## Evidências

- Commits: `4e96d46` (2021-08-17, sessões no Redis).
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example` (`SESSION_DRIVER=redis`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 e 2021-08-18); `docs/ARQUITETURA.md` (seção "Autenticação", estado anterior); `docs/postmortems/2022-04-12-deploy-travado.md` (ElastiCache "para fila e sessões").
