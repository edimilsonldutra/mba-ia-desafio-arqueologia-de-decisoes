# Horalis — arqueologia das decisões arquiteturais

Este fork reconstrói, a partir do código, do histórico do git e dos rastros deixados pelo time, as decisões arquiteturais da Horalis entre 2019 e 2025 e o retrato do sistema como ele está hoje. Nada aqui foi inventado: cada afirmação aponta para um commit, um arquivo ou um rastro, e o que as fontes não respondem está marcado como **Needs Input**.

O enunciado original do desafio está no [README do repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md).

## Onde está cada parte e em que ordem ler

| Ordem | Parte | Onde |
|-------|-------|------|
| 1 | Índice das decisões: linha do tempo, grafo de relações e candidatos descartados | [`docs/adrs/README.md`](docs/adrs/README.md) |
| 2 | As 15 ADRs, em ordem cronológica | [`docs/adrs/`](docs/adrs/) (`ADR-001` a `ADR-015`) |
| 3 | O sistema de hoje (HLD), com links para as ADRs vigentes | [`docs/HLD.md`](docs/HLD.md) |
| 4 | Diagramas C4 do sistema de hoje: contexto, containers e componentes | [`docs/c4/horalis-c1.puml`](docs/c4/horalis-c1.puml), [`horalis-c2.puml`](docs/c4/horalis-c2.puml), [`horalis-c3.puml`](docs/c4/horalis-c3.puml) |

Quem tem pouco tempo pode ler o índice e as três ADRs que mais explicam o sistema atual: [ADR-014](docs/adrs/ADR-014-schema-unico-com-tenant-id-e-escopo-global.md) (multi-tenancy), [ADR-005](docs/adrs/ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md) (fila) e [ADR-015](docs/adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md) (canais de lembrete). Para validar e gerar as imagens dos diagramas:

```
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
java -jar plantuml.jar -tsvg "docs/c4/*.puml"
```

O código, a configuração, os testes, o `docs/ARQUITETURA.md`, o postmortem e a pasta `contexto/` estão exatamente como no repositório base. Onde uma fonte parece errada ou desatualizada, isso ficou registrado nas ADRs ou no HLD.

## Ferramentas de IA e o papel de cada uma

| Ferramenta | Papel |
|------------|-------|
| Claude Code (modelo Claude Opus), no terminal, com acesso ao clone completo | Assistente principal. Exportou e leu o `git log` completo com os arquivos de cada commit, leu os rastros e o código do HEAD, propôs o mapa de decisões, redigiu os rascunhos das ADRs, do HLD e dos diagramas e rodou as verificações de hashes, caminhos e restrições. Cada afirmação foi conferida contra a fonte antes de entrar. |
| Formato dos plugins do curso (`devfullcycle/claude-mkt-place`) | Referência da estrutura de ADR (MADR), das seções do HLD e dos níveis do C4. O texto gerado por eles não foi usado direto: o gerador de ADR traduz os status e não cita commits, e o de C4 parte de um FDD que este repositório não tem. No lugar do FDD, o C4 foi alimentado com o `docker-compose.yml`, as rotas, os providers e a árvore de `app/`. |
| PlantUML com a biblioteca C4 (`!include <C4/...>`) | Validação dos três níveis com `-checkonly`, o mesmo comando do avaliador. |

## Como o trabalho foi organizado

1. **Clone completo.** Clonei sem `--depth` e anotei o último commit do base (`683762f`) para conferir as restrições no fim.
2. **Histórico primeiro.** Exportei `git log --reverse --date=short --name-status` (163 commits) e li inteiro, marcando cada commit que cria, remove ou troca um componente, uma dependência externa ou uma forma de guardar dados. Isso deu o "o quê" e o "quando" de cada candidato. Os corpos dos commits quase não ajudaram: só os três reverts têm descrição.
3. **Rastros depois, começando pelo `contexto/LEIA-ME.md`.** Li o `LEIA-ME`, as duas atas, o e-mail da DPO, o postmortem, o `docs/ARQUITETURA.md` e os dois canais do Slack, procurando o "por quê" e as alternativas de cada candidato.
4. **Código do HEAD.** Li `docker-compose.yml`, `docker/`, `.env.example`, `routes/`, `app/Http/Kernel.php`, os middlewares, os models, os comandos, o job, os canais de lembrete, as migrations e as configs relevantes, para saber o que vale hoje e separar decisão vigente de decisão substituída.
5. **Mapa de decisões.** Montei uma tabela candidato → commits → rastros → motivo (com fonte ou Needs Input), apliquei a regra dos 3 Es e cheguei a 15 ADRs e 17 candidatos descartados. Cada data foi escolhida entre as datas de commit ou rastro citadas, dentro da janela da decisão (do primeiro registro ao último commit que a implementa).
6. **ADRs, índice, HLD e C4, nessa ordem.** O HLD e o C4 vieram depois das ADRs para linkar as vigentes e não mostrar nada que já foi substituído.
7. **Verificação como o avaliador.** Extraí todos os hashes e caminhos citados e rodei `git cat-file -e` e `git log main --oneline -- <caminho>` em cada um; conferi numeração, datas e a coerência entre os metadados e as setas do Mermaid; rodei o `-checkonly` do PlantUML; e conferi o `git merge-base --is-ancestor` e o `git diff --stat` das restrições.

## Prompts usados

Prompt para o mapa de decisões, dado depois de o assistente ter lido o log e os rastros:

```
Com base no git log completo (com --name-status) e nos arquivos de contexto/,
docs/ARQUITETURA.md e docs/postmortems/, monte uma tabela de candidatas a decisão
arquitetural da Horalis, de 2019 a 2025. Para cada linha: o que foi decidido,
data do primeiro registro (discussão ou commit), commits que implementam (hash
curto e data), arquivos tocados, motivo com a fonte exata (arquivo e data da
mensagem) e alternativas citadas nas fontes. Se a fonte não disser o motivo ou
as alternativas, escreva "Needs Input" e diga o que falta saber; não complete
com o que parece razoável. Marque também onde duas fontes discordam e quais são.
Depois classifique cada linha pela regra dos 3 Es (estrutural, evidente,
estável) e diga qual dos três falha nas que não pedem ADR.
```

Prompt para redigir cada ADR a partir de uma linha do mapa:

```
Escreva a ADR-NNN em MADR, em português, para a decisão abaixo. Metadados:
Status (Accepted, Superseded, Rejected...; em inglês, como no curso), Data
AAAA-MM-DD igual à data de um commit ou rastro que você vai citar, linha
"Data sustentada por" dizendo qual, e Relações usando só os termos supersedes,
superseded by, amends, amended by, depends on ou relates to, com link para o
arquivo da outra ADR. Seções: Contexto e problema, Opções consideradas,
Decisão, Consequências (Positivas e Negativas), Divergências entre as fontes
(se houver), Needs Input (se houver) e Evidências (commits, arquivos e
rastros). Toda frase sobre motivo, alternativa ou consequência precisa vir de
uma fonte que esteja nas Evidências. Não dê opinião sobre a decisão; riscos
que você enxergar vão para uma lista separada, para o HLD.
```

Prompt para o C4, no lugar do FDD que o gerador do curso espera:

```
Não existe FDD. Use como fonte o docker-compose.yml (containers e imagens),
docker/Dockerfile, docker/entrypoint.sh, routes/web.php, routes/api.php,
app/Http/Kernel.php, app/Providers/AppServiceProvider.php, config/lembretes.php,
config/filesystems.php e a árvore de app/. Gere C1, C2 e C3 (componentes do
container da aplicação) em C4-PlantUML com !include <C4/...>, mostrando só o
que existe no HEAD. No C2, toda Rel precisa de tecnologia ou protocolo. Liste à
parte qualquer elemento que você incluiu sem ter visto no código.
```

## Erros da IA que eu peguei

1. **Motivos dados como desconhecidos antes de ler o Slack.** No primeiro mapa, montado com o `git log`, as atas e o e-mail, o assistente marcou como candidatos a Needs Input o motivo do S3 e o motivo do WhatsApp. A evidência contra: o `contexto/slack/arquitetura.md` de 2021-08-10 explica o S3 (anexo com 404 quando o upload caía numa instância e o download em outra) e o `contexto/slack/geral.md` de 2023-09-12 explica o WhatsApp (piloto com faltas de 18% para 11%; BSP descartado por custo e por ser mais um intermediário com dado de paciente). Correção: os dois canais foram lidos inteiros antes de escrever qualquer ADR, e o Needs Input ficou só para o que de fato falta (por exemplo, as alternativas ao S3 e o porquê da remoção do e-mail).
2. **Afirmação sobre um commit que o diff não sustentava.** No rascunho da [ADR-010](docs/adrs/ADR-010-migracao-da-infraestrutura-para-a-aws.md), o assistente escreveu que o `69b2887` configurou o `TrustProxies` "inclusive com o cabeçalho do ELB". O `git show 69b2887` mostra só a troca de `$proxies` para `'*'`. Seguindo o histórico do arquivo (`git log -- app/Http/Middleware/TrustProxies.php`), apareceu algo maior: o upgrade para Laravel 10 (`40d1dc9`) voltou `$proxies` para vazio, e o HEAD não confia em nenhum proxy. Correção: a ADR passou a descrever o diff real, e o desfazimento entrou como consequência na ADR-010 e como risco no [HLD](docs/HLD.md), sem mexer no código.
3. **Data fora da janela da decisão.** Para a [ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade.md), a primeira proposta foi usar a data da ata do kickoff (2019-04-02). Os commits `c5c258b` e `92b00f0`, que já implementam o monólito em Blade, são de 2019-04-01, e a janela de uma decisão termina no último commit que a implementa. Correção: a data ficou 2019-04-01, sustentada pelos commits, e a ata é citada como o registro formal do dia seguinte.

## Verificações feitas

- Todos os hashes citados nas ADRs e no índice existem no fork (`git cat-file -e`).
- Todos os caminhos citados existem no HEAD ou em algum commit da `main` (`git log main --oneline -- <caminho>`).
- 15 ADRs, numeradas de 001 a 015 sem buracos, em ordem de data; cada substituição e emenda aparece nas duas ADRs do par; cada relação dos metadados tem uma seta no Mermaid, e nenhuma seta fica sem relação.
- `git merge-base --is-ancestor 683762f main` termina com 0, e o `git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista nada.
