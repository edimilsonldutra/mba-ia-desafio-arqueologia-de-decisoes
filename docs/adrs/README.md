# Decisões arquiteturais da Horalis

Este índice é a porta de entrada das decisões reconstruídas a partir do código, do histórico do git e dos rastros (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o formato MADR, cita os commits e arquivos em que se apoia e marca como **Needs Input** o que as fontes não respondem.

Para o retrato do sistema de hoje, veja o [HLD](../HLD.md) e os diagramas C4 em [`docs/c4/`](../c4/).

## Linha do tempo

| Nº | Título | Status | Data | Link |
|----|--------|--------|------|------|
| 001 | Monólito Laravel com telas renderizadas no servidor em Blade | Accepted | 2019-04-01 | [ADR-001](ADR-001-monolito-laravel-com-blade.md) |
| 002 | Isolamento dos dados com um schema do PostgreSQL por clínica | Superseded | 2019-04-02 | [ADR-002](ADR-002-isolamento-por-schema-por-clinica.md) |
| 003 | Produção numa única VPS com deploy por script | Superseded | 2019-04-02 | [ADR-003](ADR-003-hospedagem-em-vps-unica.md) |
| 004 | Lembretes enviados de forma síncrona por um comando agendado no cron | Superseded | 2019-06-03 | [ADR-004](ADR-004-lembretes-sincronos-por-comando-agendado.md) |
| 005 | Fila no Redis com worker dedicado para os lembretes | Accepted | 2020-02-12 | [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) |
| 006 | Interface `CanalLembrete` para desacoplar o job do meio de envio | Accepted | 2020-03-10 | [ADR-006](ADR-006-interface-canal-lembrete.md) |
| 007 | Lembretes por SMS, com o Twilio como provedor | Accepted | 2020-03-10 | [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md) |
| 008 | API REST para o app do paciente, com a versão na URL (`/api/v1`) | Accepted | 2021-02-17 | [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app.md) |
| 009 | Autenticação da API com tokens opacos do Laravel Sanctum, um por dispositivo | Accepted | 2021-02-17 | [ADR-009](ADR-009-autenticacao-da-api-com-tokens-sanctum.md) |
| 010 | Migração da produção da VPS para serviços gerenciados na AWS | Accepted | 2021-06-07 | [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md) |
| 011 | Anexos no S3, com download por URL pré-assinada | Accepted | 2021-08-10 | [ADR-011](ADR-011-anexos-no-s3-com-url-pre-assinada.md) |
| 012 | Sessões do painel no Redis | Accepted | 2021-08-10 | [ADR-012](ADR-012-sessoes-no-redis.md) |
| 013 | Criptografia por campo do CPF e das notas clínicas, com hash com chave para buscar CPF | Accepted | 2022-05-03 | [ADR-013](ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md) |
| 014 | Schema único com `tenant_id` e escopo global na aplicação | Accepted | 2022-05-20 | [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) |
| 015 | WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS | Accepted | 2023-09-12 | [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) |

Vigentes hoje: 001, 005, 006, 007 (emendada pela 015), 008, 009, 010, 011, 012, 013, 014 e 015. Substituídas: 002, 003 e 004.

## Relações entre as ADRs

Cada seta corresponde a uma relação declarada nos metadados das ADRs. Substituições e emendas aparecem nos metadados das duas ADRs do par; aqui basta uma seta por par.

```mermaid
flowchart LR
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]
    ADR002["ADR-002<br/>Schema por clínica<br/>(Superseded)"]
    ADR003["ADR-003<br/>VPS única<br/>(Superseded)"]
    ADR004["ADR-004<br/>Lembretes síncronos<br/>(Superseded)"]
    ADR005["ADR-005<br/>Fila Redis + worker"]
    ADR006["ADR-006<br/>Interface CanalLembrete"]
    ADR007["ADR-007<br/>SMS via Twilio"]
    ADR008["ADR-008<br/>API REST /api/v1"]
    ADR009["ADR-009<br/>Tokens Sanctum"]
    ADR010["ADR-010<br/>Migração para a AWS"]
    ADR011["ADR-011<br/>Anexos no S3"]
    ADR012["ADR-012<br/>Sessões no Redis"]
    ADR013["ADR-013<br/>Criptografia por campo"]
    ADR014["ADR-014<br/>Schema único com tenant_id"]
    ADR015["ADR-015<br/>WhatsApp + fallback SMS"]

    ADR014 -- supersedes --> ADR002
    ADR010 -- supersedes --> ADR003
    ADR005 -- supersedes --> ADR004
    ADR015 -- amends --> ADR007
    ADR006 -- depends on --> ADR005
    ADR007 -- depends on --> ADR006
    ADR015 -- depends on --> ADR006
    ADR009 -- depends on --> ADR008
    ADR011 -- depends on --> ADR010
    ADR012 -- depends on --> ADR010
    ADR014 -- depends on --> ADR013
    ADR008 -- relates to --> ADR001
    ADR012 -- relates to --> ADR005
    ADR012 -- relates to --> ADR011
```

## Candidatos avaliados que não viraram ADR

A regra usada é a dos 3 Es: para virar ADR, a decisão precisa ser **estrutural** (muda a forma do sistema, os seus componentes ou as suas fronteiras), **evidente** (houve escolha consciente entre caminhos, registrada nas fontes) e **estável** (vale por tempo suficiente para que alguém precise saber por que é assim). Os casos abaixo foram avaliados e ficaram de fora.

| Candidato | Evidência | Por que não é ADR (3 Es) |
|-----------|-----------|--------------------------|
| Trocar o php-cs-fixer pelo Pint e reformatar o código | `d179407` e `97ab0bf` (2023-01-10); Slack #geral, 2023-01-10 | Não é estrutural: é ferramenta de formatação do time, sem efeito na arquitetura. É convenção de desenvolvimento. |
| Upgrades de framework (Laravel 6, 8, 9 e 10; PHP 8.0 e 8.2) e versionamento do `composer.lock` | `5f57d55` (2019-12-10), `2069974` (2021-01-12), `9cae2ef` (2022-09-13), `40d1dc9` (2023-07-11); Slack #arquitetura, 2023-07-05 | Não é estrutural nem houve escolha entre caminhos: é manutenção da mesma stack da [ADR-001](ADR-001-monolito-laravel-com-blade.md). "A api não mudou nada pra fora" (Rafael, 2023-07-05). |
| Atualizações de versão do PostgreSQL e do Redis | `ea99585` (2022-01-18, Postgres 13), `3962b4f` (Redis 7 e Postgres 15), `c83bd4a` (2024-05-14, Postgres 16) | Não é evidente nem estrutural: troca de versão dos mesmos componentes, sem alternativa discutida. |
| Hotfix dos lembretes 3 h adiantados (horário calculado no fuso da clínica) | `81c9949` (2022-11-08); Slack #geral, 2022-11-08 | É correção de bug, não escolha entre caminhos (falha o "evidente"). Foi registrado como consequência negativa da [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md). |
| Ajuste de timeout, tentativas e backoff do job de lembrete e do worker | `83763e2` (2024-03-12); Slack #arquitetura, 2024-03-12 | É parametrização dentro da decisão da [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), não uma decisão nova: não é estrutural. Valores de configuração mudam sem mudar a forma do sistema. |
| `withoutOverlapping` no agendamento do `lembretes:enfileirar` | Slack #arquitetura, 2020-02-11; `app/Console/Kernel.php` | Foi discutido como paliativo e entrou como detalhe da [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md). Sozinho não é estrutural. |
| Contêiner da aplicação aguardar o Postgres e rodar migrate e seed na subida | `eff7ee9` (2025-03-11); Slack #arquitetura, 2025-03-11 | Afeta só o ambiente de desenvolvimento ("compose de dev"), não a arquitetura do produto. Não é estrutural. |
| Remoção do Mailhog do compose | `9ca4b39` (2024-06-11) | Limpeza de ferramenta de desenvolvimento que perdeu uso quando o e-mail saiu dos lembretes. Nem estrutural, nem evidente (não há discussão). |
| POC de busca de pacientes com Laravel Scout e Meilisearch, revertida | `a08461f`, `0494bd3` (2023-05-16), `8629f57` (2023-05-18) e os reverts `a9de541`, `307e564` e `c99efbb` (2023-06-06); Slack #geral, 2023-05-09 a 2023-06-07 | Foi um teste de duas semanas, revertido por inteiro: nada dele existe no HEAD. Não é estrutural (o sistema que ficou não mudou de forma) nem estável (durou menos de um mês). O problema que motivou o teste, a busca por nome sem tolerância a erro de digitação, ficou como risco no [HLD](../HLD.md). |
| Imagens do compose com tag fixa | `989d7cc` (2025-11-18) | Boa prática de reprodutibilidade do ambiente, sem escolha arquitetural. Não é estrutural. |
| Gzip no nginx | `239b90b` | Ajuste de configuração do servidor web. Não é estrutural. |
| Extração da disponibilidade da agenda para um serviço | `e3b2252` (2025-01-21), `8cd4f7d` | Refatoração interna do monólito, sem mudança de componentes nem de fronteiras, e sem discussão registrada (falha o "evidente"). |
| Evento `AgendamentoStatusAlterado` com listeners de log e de lista de espera | `8aad4ed` (2022-10-04), `9c5c3ab`, `3f24942` | Mecanismo interno do Laravel dentro do mesmo processo (listeners síncronos), sem alternativa discutida nas fontes. Não é estrutural nem evidente. |
| Remoção do canal de e-mail dos lembretes | `5b4aca3` (2023-12-05) | É a limpeza do código depois da [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md), que já tinha tirado o e-mail da cadeia de canais. O porquê ficou como Needs Input naquela ADR. |
| Identificação da clínica pelo dono do token na API | `9356b12` (2022-07-12) | É a implementação do que a ata de 2022-05-20 já previa para a [ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) ("ou do token, na API"); não é uma decisão nova. Está registrada nela. |
| Sentry para captura de erros | `2bc64ae` (2019-09-10), `4e03756` | Ferramenta de observabilidade plugada no handler de exceções, trocável sem mudar a forma do sistema, e sem nenhuma discussão nas fontes. Não é estrutural nem evidente. |
| Separar a agenda num microsserviço em 2020 | `docs/ARQUITETURA.md` (seção "Próximos passos", commit `fd9a487`) | Foi um plano escrito, não uma decisão tomada: nenhum commit ou rastro mostra a separação, e o HEAD é um monólito. Falha o "evidente" e o "estável". Registrado como divergência na [ADR-001](ADR-001-monolito-laravel-com-blade.md). |
