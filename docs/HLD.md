# HLD — Horalis (estado atual)

Retrato da Horalis no HEAD do repositório, conferido no código, no `docker-compose.yml` e na configuração. Onde uma informação só existe nos rastros (por exemplo, a infraestrutura de produção, que não está versionada), o texto diz isso. Onde uma escolha tem ADR vigente, ela está linkada. O `docs/ARQUITETURA.md` de 2019 está desatualizado em quase todas as seções (schema por clínica, lembrete síncrono por e-mail, anexos em disco, sessão em arquivo, VPS) e não deve ser usado como referência do estado atual.

## 1. Objetivo técnico

A Horalis é um SaaS multi-clínica de agendamento. Tecnicamente, o sistema precisa:

- oferecer à equipe de cada clínica (recepção, profissionais e admin) um painel web para agenda, pacientes, profissionais, lista de espera e anexos;
- oferecer ao app do paciente uma API estável para ver horários livres, marcar, remarcar, listar e cancelar agendamentos;
- enviar lembretes automáticos de consulta, com antecedência de 24 horas, pelo canal que o paciente lê;
- manter os dados de cada clínica isolados das demais e proteger os dados sensíveis de pacientes (LGPD);
- fazer deploy de mudanças de esquema sem janela proporcional ao número de clínicas (centenas; 900 ativas em 2025-02, segundo o Slack #geral).

## 2. Arquitetura geral

Um monólito Laravel 10 em PHP 8.2 ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md)), com três processos a partir da mesma imagem: a aplicação web (PHP-FPM atrás do nginx), o worker de filas e o scheduler. O painel é renderizado no servidor em Blade; a API REST versionada (`/api/v1`) mora no mesmo código ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app.md)).

- **Dados:** PostgreSQL com schema único e coluna `tenant_id`, isolado por escopo global na aplicação ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)); CPF e notas clínicas criptografados por campo ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- **Redis:** fila, cache (inclusive os locks de deduplicação dos lembretes) e sessão ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)).
- **Armazenamento de objetos:** anexos no S3, entregues por URL pré-assinada ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- **Integrações externas:** WhatsApp Cloud API da Meta (canal principal) e Twilio (SMS de fallback) para lembretes ([ADR-006](adrs/ADR-006-interface-canal-lembrete.md), [ADR-007](adrs/ADR-007-sms-via-twilio-para-lembretes.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)); Sentry para erros.

**Produção (fonte: rastros, não versionada):** AWS, com RDS (PostgreSQL), ElastiCache (Redis), S3, duas ou mais instâncias da aplicação atrás de um balanceador, worker em contêiner e deploy por pipeline ([ADR-010](adrs/ADR-010-migracao-da-infraestrutura-para-a-aws.md); `docs/postmortems/2022-04-12-deploy-travado.md`; Slack #arquitetura de 2021-06-07 e 2021-08-10). O repositório não tem infraestrutura como código nem a definição da pipeline.

**Desenvolvimento (fonte: `docker-compose.yml`):** os mesmos papéis em contêineres, com um mock de S3 no lugar do S3 real.

## 3. Componentes

### Containers (do `docker-compose.yml`)

| Container | Imagem / comando | Papel |
|-----------|------------------|-------|
| `nginx` | `nginx:1.27.5-alpine`, porta 8080 | Servidor HTTP: entrega `public/` e encaminha PHP via FastCGI para `app:9000`; gzip ligado; corpo até 20 MB. |
| `app` | `horalis-app:dev` (build de `docker/Dockerfile`, `php:8.2.34-fpm-bookworm`) | PHP-FPM com o Laravel: painel, API e health. O `docker/entrypoint.sh` espera o Postgres, roda `migrate` e `db:seed` e só então marca o contêiner como pronto. |
| `worker` | mesma imagem; `php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60` | Consome a fila e envia os lembretes. |
| `scheduler` | mesma imagem; `php artisan schedule:work` | Dispara o `lembretes:enfileirar` a cada 10 minutos. |
| `postgres` | `postgres:16.15-alpine` | Banco principal (`horalis`) e banco de testes (`horalis_test`, criado por `docker/postgres/criar-banco-testes.sql`). |
| `redis` | `redis:7.2.16-alpine` | Fila, cache e sessão. |
| `s3` | `adobe/s3mock:4.7.0`, porta 9090 | S3 local com o bucket `horalis-anexos`. Em produção, o S3 da AWS. |

### Componentes do container da aplicação (`app/`)

| Componente | Onde | Responsabilidade |
|------------|------|------------------|
| Middlewares HTTP | `app/Http/Kernel.php`, `app/Http/Middleware/` | `TrustProxies`, CORS, sessão e CSRF no grupo `web`, throttle no grupo `api`; `auth` / `auth:sanctum`; `tenant` (`IdentificarTenant`). |
| Tenancy | `app/Tenancy/` (`TenantContext`, `TenantScope`, `BelongsToTenant`), `app/Http/Middleware/IdentificarTenant.php` | Define a clínica da requisição a partir do usuário ou paciente autenticado e filtra/preenche `tenant_id` nos models ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)). |
| Controllers do painel | `app/Http/Controllers/*.php` + `resources/views/` | Login da equipe, agenda, agendamentos (criação e mudança de status), pacientes (cadastro, listagem, busca por CPF), profissionais, lista de espera e anexos. |
| API v1 | `app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php` | Token do paciente, horários livres, agendamentos do paciente (listar, marcar/remarcar, cancelar) ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app.md), [ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-sanctum.md)). |
| Agenda | `app/Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula horários livres a partir das faixas do profissional, bloqueios, feriados e agendamentos; detecta conflito. Usado pelo painel e pela API. |
| Models | `app/Models/` | `Tenant`, `User`, `Profissional`, `Servico`, `Disponibilidade`, `Bloqueio`, `Paciente`, `Agendamento`, `Anexo`, `ListaEspera`. |
| Criptografia | `app/Criptografia/HashCpf.php`, casts `encrypted` em `Paciente` e `Agendamento` | Criptografia por campo e hash HMAC-SHA256 do CPF ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)). |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no disco `s3` em `tenants/{tenant}/agendamentos/{agendamento}/{uuid}.{ext}` e gera URL temporária de 10 minutos ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)). |
| Lembretes | `app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/` | Seleção e enfileiramento por clínica (no fuso da clínica), job na fila `notificacoes`, cadeia de canais `whatsapp > sms` via `FabricaDeCanais` e `CanalComFallback` ([ADR-005](adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md), [ADR-006](adrs/ADR-006-interface-canal-lembrete.md), [ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)). |
| Eventos de agendamento | `app/Events/AgendamentoStatusAlterado.php`, `app/Listeners/` | Listeners síncronos: registra a mudança de status no log e, em cancelamentos, marca como avisadas as entradas da lista de espera da data. |
| Comandos administrativos | `app/Console/Commands/` | `relatorios:faltas` (taxa de faltas por profissional) e `pacientes:criptografar` (conversão de dados antigos). |
| Tratamento de erros | `app/Exceptions/Handler.php` | Envia exceções não tratadas ao Sentry. |

## 4. Fluxo de requisição

### Painel (equipe da clínica)

1. O navegador chama o nginx, que encaminha para o PHP-FPM.
2. O grupo `web` inicia a sessão no Redis e valida CSRF; `auth` exige login (sessão); `tenant` carrega a clínica do `tenant_id` do usuário e a guarda no `TenantContext`.
3. O controller consulta os models; o `TenantScope` acrescenta `where tenant_id = ?` em toda consulta Eloquent e o `BelongsToTenant` preenche o `tenant_id` na criação.
4. A resposta é uma view Blade. Mudanças de status passam por `Agendamento::alterarStatus`, que dispara `AgendamentoStatusAlterado`.

### API do app do paciente

1. `POST /api/v1/auth/token` recebe e-mail, senha, slug da clínica e nome do dispositivo; com a clínica no contexto, valida o paciente e devolve um token Bearer do Sanctum.
2. Nas demais rotas, `auth:sanctum` resolve o paciente pelo token e `tenant` usa o `tenant_id` do paciente dono do token.
3. A marcação roda numa transação com `lockForUpdate` no profissional, checa conflito e se o horário está entre os livres (409 se foi ocupado, 422 se está fora da agenda) e, em remarcação, cancela o agendamento anterior.

### Lembretes (assíncrono)

1. O `scheduler` roda `lembretes:enfileirar` a cada 10 minutos, com `withoutOverlapping`.
2. Para cada clínica, calcula "agora" no fuso da clínica e seleciona agendamentos `agendado` ou `confirmado`, sem lembrete enviado, que começam nas próximas 24 horas.
3. Para cada um, um `Cache::add` no Redis (validade de 1 hora) impede despacho duplicado; o job `EnviarLembreteAgendamento` vai para a fila `notificacoes`.
4. O `worker` executa o job (timeout de 30 s, 3 tentativas, backoff de 30, 120 e 300 s): recarrega o agendamento, monta a mensagem e chama a cadeia de canais — WhatsApp se o paciente aceitou e tem telefone; senão, ou se falhar, SMS. Grava `lembrete_enviado_em`.

### Anexos

Upload pelo painel (`POST /agendamentos/{id}/anexos`, até 10 MB, pdf/jpg/png/txt) grava no S3; o download (`GET /anexos/{id}`) confere login e clínica e redireciona para uma URL pré-assinada de 10 minutos.

## 5. Modelo de dados

Banco PostgreSQL, schema único. Todas as tabelas da clínica têm `tenant_id` com chave estrangeira para `tenants`.

| Tabela | Campos principais | Observações |
|--------|-------------------|-------------|
| `tenants` | `nome`, `slug` (único), `timezone` | A clínica. A coluna `schema` foi removida em 2022. |
| `users` | `tenant_id`, `name`, `email`, `password`, `papel` (`admin`, `recepcao`, `profissional`) | Login da equipe. |
| `profissionais` | `nome`, `especialidade`, `registro`, `email`, `ativo` | |
| `servicos` | `nome`, `duracao_minutos` | Define o fim do agendamento. |
| `disponibilidades` | `profissional_id`, `dia_semana`, `hora_inicio`, `hora_fim` | Faixas semanais. |
| `bloqueios` | `profissional_id` (nulo = clínica toda), `data`, `data_fim`, `motivo` | |
| `pacientes` | `nome`, `cpf` (criptografado), `cpf_hash`, `telefone`, `email`, `data_nascimento`, `senha`, `aceita_whatsapp` | E-mail único por clínica. |
| `agendamentos` | `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim`, `status`, `notas_clinicas` (criptografado), `lembrete_enviado_em`, `link_teleconsulta`, `convenio` | Status: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`. |
| `anexos` | `agendamento_id`, `caminho` (chave no S3), `nome_original`, `tipo`, `tamanho` | |
| `lista_espera` | `paciente_id`, `profissional_id`, `servico_id`, `data_desejada`, `observacao`, `avisado_em` | |
| `personal_access_tokens` | `tokenable` (o paciente), `name` (dispositivo), `token`, `last_used_at`, `expires_at` | Tokens do Sanctum. |
| `failed_jobs`, `password_resets` | | Padrão do Laravel. |

## 6. Interfaces públicas

| Interface | Rotas / contrato | Autenticação |
|-----------|------------------|--------------|
| Painel web | `/login`, `/logout`, `/agenda`, `/agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}`, `/pacientes`, `/pacientes/busca`, `/pacientes/{id}`, `POST /pacientes`, `/profissionais`, `/lista-espera` | Sessão (cookie) + clínica do usuário |
| API v1 (app do paciente) | `POST /api/v1/auth/token`; `GET /api/v1/horarios`; `GET`, `POST /api/v1/agendamentos`; `DELETE /api/v1/agendamentos/{id}` | Bearer token do Sanctum + clínica do dono do token |
| Health | `GET /health` → `{"status":"ok"}` | Nenhuma |
| Saídas | WhatsApp Cloud API (`graph.facebook.com`, template `lembrete_consulta`), Twilio (`api.twilio.com`), S3, Sentry | Token, Basic Auth, credenciais AWS e DSN, todos por variável de ambiente |

A regra de compatibilidade da API é não quebrar a `v1`; mudança incompatível vira `/api/v2` ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-para-o-app.md)).

## 7. Escalabilidade

- A aplicação é stateless: sessão no Redis e arquivos no S3 ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md), [ADR-012](adrs/ADR-012-sessoes-no-redis.md)), então dá para ter várias instâncias atrás do balanceador; em produção são pelo menos duas.
- O trabalho lento (chamadas a WhatsApp e SMS) sai da requisição e vai para a fila; o worker escala separado.
- Mudança de esquema é uma migration só, independentemente do número de clínicas ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- Os pontos de concentração são o banco único (RDS de uma instância, segundo o postmortem) e o Redis único, que atende fila, cache e sessão.
- O `lembretes:enfileirar` percorre todas as clínicas em sequência a cada 10 minutos, num único processo.
- A busca de pacientes por nome é `ilike` no banco. Um motor de busca (Scout com Meilisearch) foi testado em 2023 e revertido; o caso está entre os [candidatos descartados](adrs/README.md#candidatos-avaliados-que-não-viraram-adr) do índice.

## 8. Segurança

- **Isolamento entre clínicas:** escopo global por `tenant_id` nos models e clínica derivada do usuário ou do dono do token, nunca de parâmetro do cliente nas rotas autenticadas; coberto por testes de isolamento em `tests/Feature/Tenancy/` ([ADR-014](adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)).
- **Dados sensíveis:** CPF e notas clínicas criptografados por campo com a `APP_KEY`; busca de CPF por HMAC-SHA256 com `CPF_HASH_KEY` separada; CPF e senha ocultos na serialização do paciente ([ADR-013](adrs/ADR-013-criptografia-de-cpf-e-notas-clinicas-por-campo.md)).
- **Autenticação:** equipe por sessão (senha com hash); paciente por token opaco do Sanctum, revogável apagando a linha ([ADR-009](adrs/ADR-009-autenticacao-da-api-com-tokens-sanctum.md)); throttle nas rotas da API.
- **Anexos:** bucket privado; download só por URL pré-assinada de 10 minutos, gerada depois de conferir login e clínica; validação de tipo e tamanho no upload ([ADR-011](adrs/ADR-011-anexos-no-s3-com-url-pre-assinada.md)).
- **WhatsApp:** só para paciente com consentimento (`aceita_whatsapp`) ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)).
- **Segredos:** credenciais de Twilio, Meta, AWS, Sentry e as chaves de criptografia vêm do ambiente; o `.env.example` traz valores fixos só de desenvolvimento.

## 9. Observabilidade

- **Erros:** Sentry (`sentry/sentry-laravel` 4) via `app/Exceptions/Handler.php`; `SENTRY_TRACES_SAMPLE_RATE=0` no `.env.example`, ou seja, sem tracing por padrão.
- **Logs:** canal `stderr` no ambiente atual. Registram mudanças de status de agendamento (com usuário, de/para), avisos da lista de espera e falhas de envio por canal de lembrete (`Falha ao enviar lembrete por ...`).
- **Health check:** `GET /health` na aplicação; no compose, o contêiner `app` só fica saudável depois de migrations e seed.
- **Filas:** jobs que esgotam as tentativas vão para `failed_jobs` (reprocessáveis com `queue:retry`, como no incidente de 2022).
- Não há métricas de negócio ou de fila expostas pela aplicação.

## 10. Riscos

Riscos observados no código e nas fontes. Não são decisões: ficam aqui para quem for decidir.

1. **Isolamento depende da disciplina do código.** O `TenantScope` só filtra quando há clínica no contexto, e consultas com `DB::table` ou SQL cru não passam pelo escopo. O job de lembrete, os comandos e os listeners rodam sem contexto de clínica e dependem de filtrar `tenant_id` explicitamente (`EnfileirarLembretes`, `RelatorioFaltas` e `AvisarListaEspera` filtram; `CriptografarDadosPacientes` usa `DB::table` de propósito em todas as clínicas).
2. **Proxy confiável desfeito.** O `TrustProxies` voltou para `$proxies` vazio no upgrade para Laravel 10 (`40d1dc9`), depois de ter sido configurado para o balanceador em `69b2887`. Atrás de um balanceador, isso pode afetar IP do cliente, esquema (HTTPS) das URLs geradas e o throttle da API. O efeito em produção não está nas fontes.
3. **Tokens do app sem expiração.** `config/sanctum.php` tem `expiration => null`; o token vale até ser apagado.
4. **Lista de espera não avisa o paciente.** O listener `AvisarListaEspera` só grava `avisado_em` e escreve no log; nenhum canal envia mensagem.
5. **Redis como ponto único.** Fila, cache (incluindo os locks anti-duplicação) e sessão estão no mesmo Redis; uma falha derruba o login do painel e os lembretes ao mesmo tempo.
6. **Deduplicação de lembretes por TTL.** O lock de 1 hora no cache e o `lembrete_enviado_em` evitam duplicados na maior parte dos casos, mas se o job enviar e falhar antes de gravar `lembrete_enviado_em`, a nova tentativa reenvia (o problema do SMS duplicado de 2024-03 mostra que o cenário existe).
7. **Busca por nome limitada.** `ilike` não tolera erro de digitação nem ausência de acento, o problema que motivou o teste de 2023 com Scout e Meilisearch, revertido (ver os [candidatos descartados](adrs/README.md#candidatos-avaliados-que-não-viraram-adr)).
8. **Infraestrutura sem registro no repositório.** Não há IaC nem definição da pipeline; o desenho de produção só aparece em rastros de 2021 e 2022 e pode ter mudado ([ADR-010](adrs/ADR-010-migracao-da-infraestrutura-para-a-aws.md), Needs Input).
9. **Gestão das chaves de criptografia.** Perder ou vazar a `APP_KEY` ou a `CPF_HASH_KEY` compromete os dados sensíveis; onde ficam e como são rotacionadas não está nas fontes.
10. **Documentação de 2019 desatualizada.** O `docs/ARQUITETURA.md` descreve um sistema que não existe mais e pode levar pessoas e agentes de IA a tratar como vigente o que mudou; as ADRs e este HLD são a referência atual.
