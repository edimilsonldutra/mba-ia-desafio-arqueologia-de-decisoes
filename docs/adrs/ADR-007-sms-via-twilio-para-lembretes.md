# ADR-007: Lembretes por SMS, com o Twilio como provedor

- **Status:** Accepted
- **Data:** 2020-03-10
- **Data sustentada por:** discussão de 2020-03-10 no `contexto/slack/arquitetura.md`; commit `8aad430` (2020-03-12)
- **Decisores:** Rafael Lima, com Helena Duarte, Juliana Prado e Marcos Teixeira
- **Relações:** depends on [ADR-006](ADR-006-interface-canal-lembrete.md); amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)

## Contexto e problema

Em março de 2020 as clínicas relataram que o paciente não lia o e-mail de lembrete; na Odonto Vila Mariana as faltas subiram para 22% em fevereiro (Helena, 2020-03-10). Elas pediam SMS e, muitas, WhatsApp.

## Opções consideradas

1. Continuar só no e-mail, melhorando texto e horário (por exemplo, 24 h e 2 h antes) — proposta do Marcos.
2. SMS por um provedor externo.
3. WhatsApp — considerado "bem burocrático" no canal oficial naquele momento (Juliana).

## Decisão

Opção 2. Ficar só no e-mail "não resolve as faltas", porque o paciente não abre o e-mail, e não é questão de horário (Helena e Rafael). O provedor é externo ("não vou inventar nada"), e o escolhido foi o Twilio, pela API simples e por ter número brasileiro (Rafael). O SMS foi para produção primeiro nas três parceiras e depois para as demais (2020-03-16).

## Consequências

### Positivas

- Os lembretes passaram a chegar por um meio que o paciente lê mais do que o e-mail.
- O Twilio é chamado por HTTP (`app/Lembretes/Canais/SmsTwilio.php`) por trás da interface da [ADR-006](ADR-006-interface-canal-lembrete.md).

### Negativas

- Custo por mensagem (Helena perguntou e recebeu "uns centavos" numa planilha que não está nas fontes).
- Dependência de um provedor externo: em 2024-03-11 a instabilidade do Twilio deixou jobs presos e alguns lembretes repetidos (Slack #arquitetura, 2024-03-12).
- Em 2023, o SMS ainda correspondia a 18% de faltas no piloto, o que levou ao WhatsApp como canal principal ([ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md)), mantendo o SMS como fallback.

## Needs Input

- Needs Input: se outros provedores de SMS foram comparados com o Twilio. As fontes só registram os motivos a favor dele.
- Needs Input: o custo por SMS que embasou a decisão (planilha citada no Slack em 2020-03-11, não exportada).

## Evidências

- Commits: `8aad430` (2020-03-12, canal de SMS com Twilio), `16d93d2` (2023-09-12, SMS passa a ser fallback).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10 a 2020-03-16 e 2024-03-12); `contexto/slack/geral.md` (2023-09-12).
