# ADR-006: Interface `CanalLembrete` para desacoplar o job do meio de envio

- **Status:** Accepted
- **Data:** 2020-03-10
- **Data sustentada por:** discussão de 2020-03-10 no `contexto/slack/arquitetura.md`; commit `850b301` (2020-03-10)
- **Decisores:** Rafael Lima, com Helena Duarte, Juliana Prado e Marcos Teixeira
- **Relações:** depends on [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md)

## Contexto e problema

As clínicas pediam lembrete por SMS e, no futuro, por WhatsApp ([ADR-007](ADR-007-sms-via-twilio-para-lembretes.md)). Helena pediu para "deixar preparado" para o WhatsApp. O envio estava dentro do job `EnviarLembreteAgendamento`, criado na [ADR-005](ADR-005-fila-redis-com-worker-dedicado-para-lembretes.md).

## Opções consideradas

1. O job chamar diretamente o provedor de cada meio (por exemplo, o Twilio).
2. Uma interface `CanalLembrete`, com o e-mail, o SMS e os meios futuros como implementações.
3. Para a escolha do canal: configuração por clínica (pergunta da Juliana) ou um canal único para todos, configurado no `.env`.

## Decisão

Opção 2: "o job não chama o Twilio direto" (Rafael). A interface `CanalLembrete` tem um método de envio para o paciente e a mensagem; o e-mail virou uma implementação (`EmailCanal`) e o SMS outra. Para a escolha do canal, ficou "por enquanto simples": um canal para todo mundo, configurado no `.env`.

## Consequências

### Positivas

- Em 2023 o WhatsApp entrou como mais uma implementação, com uma cadeia que tenta o WhatsApp e cai para o SMS, "quase sem mexer no job" (Marcos); "a interface de 2020 se pagou" (Juliana, Slack #geral, 2023-09-12). Ver [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-sms.md).
- Em desenvolvimento, um `LogCanal` (`8e6ba6a`) substitui os provedores reais.

### Negativas

- O canal é o mesmo para todas as clínicas: não há escolha por clínica, que ficou para depois.

## Evidências

- Commits: `850b301` (2020-03-10, interface de canal para os lembretes), `8e6ba6a` (2020-07-08, canal de log em desenvolvimento), `16d93d2` (2023-09-12, cadeia com fallback sobre a mesma interface).
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Lembretes/Canais/EmailCanal.php` (removido em `5b4aca3`), `app/Lembretes/Canais/LogCanal.php`, `app/Jobs/EnviarLembreteAgendamento.php`.
- Rastros: `contexto/slack/arquitetura.md` (2020-03-10); `contexto/slack/geral.md` (2023-09-12).
