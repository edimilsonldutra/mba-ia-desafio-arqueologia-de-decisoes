# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Data sustentada por:** mensagens de 2023-06-06 no `contexto/slack/geral.md`; reverts `a9de541`, `307e564` e `c99efbb` (2023-06-06)
- **Decisores:** Rafael Lima, a partir do teste de Marcos Teixeira e Thiago Fonseca
- **Relações:** nenhuma

## Contexto e problema

As clínicas grandes reclamavam da busca de pacientes por nome: com erro de digitação ou sem acento, a recepção não encontrava o paciente (Marcos, 2023-05-09). Marcos e Thiago propuseram testar um buscador que tolera esses erros. Rafael aceitou como teste: "duas semanas e a gente decide".

## Opções consideradas

1. Adotar o Laravel Scout com o Meilisearch, num contêiner ao lado do worker.
2. Manter a busca no banco e, se preciso, melhorar o filtro por nome.

## Decisão

A proposta (opção 1) foi rejeitada e revertida depois do teste; ficou a opção 2. Resultado do teste: "não compensou" (Marcos, 2023-06-06). É mais um serviço para manter (índice, reindexação quando falha, backup, alerta) e, para o volume atual, a diferença foi pequena. A maior clínica tem uns 30 mil pacientes e a busca no banco dá conta (Thiago). Rafael: "era pra isso que servia o teste. pode reverter". Saíram o Scout, o Meilisearch do compose e a busca nova, em três reverts; o contêiner foi desligado em 2023-06-07.

## Consequências

### Positivas

- Nenhum serviço novo para operar, e nenhuma cópia adicional dos dados de pacientes fora do banco.
- O teste já tinha mostrado o custo operacional: em 2023-05-23 o Meilisearch reiniciou de madrugada e o índice da Serra Azul ficou desatualizado, até ser reindexado (Slack, 2023-05-24).

### Negativas

- O problema original continua: a busca por nome no HEAD é um `ilike '%termo%'` no banco (`PacienteController::index`), que não tolera erro de digitação.

## Needs Input

- Needs Input: os números do teste. Marcos prometeu trazer "os números" e Thiago falou em "diferença pequena", mas as medições não estão nas fontes.

## Evidências

- Commits: `a08461f` (2023-05-16, busca com Scout, POC), `0494bd3` (2023-05-16, Meilisearch no compose), `8629f57` (2023-05-18, indexa pacientes), `a9de541`, `307e564` e `c99efbb` (2023-06-06, reverts dos três).
- Arquivos: `config/scout.php` (criado em `a08461f`, removido em `c99efbb`), `app/Http/Controllers/PacienteController.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/geral.md` (2023-05-09 a 2023-06-07).
