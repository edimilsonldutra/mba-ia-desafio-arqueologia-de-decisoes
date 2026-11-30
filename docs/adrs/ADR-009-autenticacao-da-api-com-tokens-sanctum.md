# ADR-009: Autenticação da API com tokens opacos do Laravel Sanctum, um por dispositivo

- **Status:** Accepted
- **Data:** 2021-02-17
- **Data sustentada por:** discussão de 2021-02-17 no `contexto/slack/arquitetura.md`; commits `4381c6b` (2021-03-02) e `e75f608` (2021-03-04)
- **Decisores:** Rafael Lima e Beatriz Nogueira, com Juliana Prado
- **Relações:** depends on [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app.md)

## Contexto e problema

A API do app do paciente ([ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app.md)) precisava autenticar pacientes. Um requisito apareceu na discussão: poder derrubar o acesso quando o paciente perde o celular ou quando a clínica bloqueia o paciente (Juliana).

## Opções consideradas

1. JWT com o pacote jwt-auth (do autor tymon), que a Beatriz já usava no emprego anterior.
2. JWT com blacklist no cache ou token curto com refresh, para permitir revogação.
3. Laravel Sanctum, com token opaco guardado no banco.

## Decisão

Opção 3, com um token por dispositivo. JWT stateless é difícil de revogar, e as saídas propostas (blacklist ou refresh) seriam "reinventar sessão em cima de JWT" (Rafael). Com o Sanctum, revogar é apagar a linha do token; além disso, é um pacote oficial do Laravel, com uma dependência de terceiro a menos (Beatriz).

## Consequências

### Positivas

- Revogação simples: o token é uma linha em `personal_access_tokens`.
- O login do paciente (`POST /api/v1/auth/token`) devolve um token Bearer com o nome do dispositivo.

### Negativas

- Cada requisição autenticada consulta o token no banco.
- Com o schema por clínica ([ADR-002](ADR-002-isolamento-por-schema-por-clinica.md)), a tabela de tokens ficou no schema da clínica, e o app precisava mandar o slug da clínica no login e no cabeçalho `X-Clinica` para o middleware ajustar o `search_path` antes do Sanctum (Slack, 2021-02-18). Na unificação ([ADR-014](ADR-014-schema-unico-com-tenant-id-e-escopo-global.md)), a clínica passou a ser identificada pelo dono do token (`9356b12`).
- Os pacientes passaram a ter senha (`e75f608`), um dado a mais para proteger.

## Evidências

- Commits: `4381c6b` (2021-03-02, instala o Sanctum), `e75f608` (2021-03-04, login do paciente por token), `9356b12` (2022-07-12, tenant identificado pelo dono do token).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`, `database/migrations/2021_03_04_111500_add_senha_to_pacientes_table.php`.
- Rastros: `contexto/slack/arquitetura.md` (2021-02-17 e 2021-02-18).
