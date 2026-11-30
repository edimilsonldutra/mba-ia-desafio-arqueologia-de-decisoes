# ADR-001: Monólito Laravel com telas renderizadas no servidor em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Data sustentada por:** commits `c5c258b` e `92b00f0` (2019-04-01); a decisão foi registrada na ata do kickoff técnico no dia seguinte (2019-04-02)
- **Decisores:** Rafael Lima (CTO) e Juliana Prado, com Helena Duarte (CEO) no kickoff
- **Relações:** relates to [ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app.md) (a API do app mora dentro deste monólito)

## Contexto e problema

A Horalis começou como um MVP para três clínicas parceiras, com prazo de três meses e entrada em produção no começo de julho de 2019. O escopo era agenda por profissional, cadastro de pacientes, marcação pela recepção, lembrete por e-mail e um relatório simples: telas de formulário e listagem. O time técnico eram duas pessoas, ambas com experiência em PHP e Laravel.

## Opções consideradas

1. Monólito em PHP com Laravel, telas renderizadas no servidor em Blade, sem front-end separado.
2. Back-end em Node com uma SPA em React.

## Decisão

Opção 1. A ata do kickoff registra três motivos: o time domina PHP e Laravel; o prazo de três meses não comporta aprender uma stack nova nem manter dois projetos (API + front); e as telas do MVP não pedem interface dinâmica. A opção 2 foi descartada porque ninguém tinha experiência real com Node + React e o prazo não comportava a curva de aprendizado. O commit `92b00f0` ("vamos de blade puro") remove do esqueleto do Laravel o `package.json`, o `webpack.mix.js` e os componentes Vue.

## Consequências

### Positivas

- Um projeto só, sem build de JavaScript: o MVP entrou no ar para as três parceiras em 2019-07-01 (Slack #arquitetura).
- Quando o app do paciente chegou, em 2021, a API foi construída dentro do mesmo monólito (`routes/api.php`), reaproveitando models e regras ([ADR-008](ADR-008-api-rest-versionada-na-url-para-o-app.md)).
- No HEAD a aplicação continua sendo um monólito Laravel (hoje Laravel 10 e PHP 8.2), com painel em Blade e CSS simples em `public/css/painel.css`.

### Negativas

- A própria ata registra que a escolha poderia ser revista "se houver app ou front mais rico". Para o app do paciente foi preciso criar uma API à parte das telas.
- Painel, API, comandos agendados e worker compartilham um único código e uma única imagem: qualquer mudança passa pelo mesmo deploy.

## Divergências entre as fontes

O `docs/ARQUITETURA.md` (julho de 2019) lista como próximo passo "separar a agenda num microsserviço em 2020". Nenhum commit nem rastro posterior registra essa separação, e o HEAD continua sendo um monólito, com a agenda em `app/Agenda/Disponibilidade.php`. Esta ADR adota o código e o histórico como fonte do que vale hoje e trata a frase do documento como um plano que não foi executado.

## Needs Input

- Needs Input: não há registro de que o plano do microsserviço de agenda tenha sido discutido e abandonado formalmente, nem por quê. Falta saber se ele chegou a ser avaliado.

## Evidências

- Commits: `c5c258b` (2019-04-01, projeto inicial em Laravel 5.8), `92b00f0` (2019-04-01, remove o front-end do esqueleto, "vamos de blade puro"), `40d1dc9` (2023-07-11, upgrade para Laravel 10 e PHP 8.2, mantendo a mesma arquitetura).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`, `webpack.mix.js` (removido em `92b00f0`).
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2, "Stack e forma de construir o sistema"); `docs/ARQUITETURA.md` (seções "Visão geral" e "Próximos passos"); `contexto/slack/arquitetura.md` (2019-07-01, MVP no ar).
