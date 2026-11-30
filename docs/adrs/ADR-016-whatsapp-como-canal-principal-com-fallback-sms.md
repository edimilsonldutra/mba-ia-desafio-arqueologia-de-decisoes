# ADR-016: WhatsApp pela Cloud API da Meta como canal principal dos lembretes, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Data sustentada por:** anúncio e discussão de 2023-09-12 no `contexto/slack/geral.md`; commit `16d93d2` (2023-09-12)
- **Decisores:** Rafael Lima, com Juliana Prado e Marcos Teixeira
- **Relações:** amends [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md); depends on [ADR-006](ADR-006-interface-canal-lembrete.md)

## Contexto e problema

O WhatsApp era pedido pelas clínicas desde 2020, mas foi adiado por ser "bem burocrático" no canal oficial ([ADR-007](ADR-007-sms-via-twilio-para-lembretes.md)). Em julho e agosto de 2023 houve um piloto com 40 clínicas: as faltas caíram de 18% para 11% (Rafael, 2023-09-12).

## Opções consideradas

1. Ficar só no SMS, que já funcionava (pergunta do Thiago).
2. WhatsApp por um BSP (provedor intermediário de WhatsApp Business), "o caminho mais comum" segundo o Thiago.
3. WhatsApp direto pela Cloud API da Meta.

## Decisão

Opção 3, com o WhatsApp como canal principal em todas as clínicas e o SMS como fallback. O WhatsApp só vai para paciente com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes.

- Ficar só no SMS foi descartado: o SMS é o 18% do piloto, é caro por mensagem e o paciente lê muito menos que o WhatsApp (Rafael).
- BSP foi descartado depois de olharem dois: cobram por mensagem em cima do que a Meta já cobra e seriam mais um intermediário guardando dado de paciente (Juliana).
- A Cloud API direta ficou simples: template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete (Rafael).

A implementação é uma cadeia sobre a interface da [ADR-006](ADR-006-interface-canal-lembrete.md): `CanalComFallback` tenta os canais na ordem de `config('lembretes.canais')` (`whatsapp`, `sms`), pulando os que não aceitam o paciente. Esta ADR emenda a [ADR-007](ADR-007-sms-via-twilio-para-lembretes.md): o SMS pelo Twilio continua, mas deixa de ser o canal único e passa a ser o fallback.

## Consequências

### Positivas

- Faltas menores nas clínicas do piloto (18% para 11%).
- Entrou como mais uma implementação de `CanalLembrete`, quase sem mexer no job (Marcos).
- Sem intermediário guardando dado de paciente.

### Negativas

- Depende de template aprovado pela Meta e do aceite do paciente; o aceite foi para o cadastro no painel, e no app só "na próxima versão" (Beatriz).
- Dois provedores externos na cadeia de lembretes (Meta e Twilio), com credenciais e falhas diferentes.
- O e-mail saiu da cadeia de canais (`config/lembretes.php` só lista `whatsapp` e `sms`), e o `EmailCanal` foi removido em `5b4aca3` (2023-12-05).

## Needs Input

- Needs Input: por que o e-mail não ficou como último fallback para pacientes sem telefone. A remoção (`5b4aca3`) é um `chore` sem descrição, e nenhum rastro discute isso.

## Evidências

- Commits: `174d1ba` (2023-09-05, canal de WhatsApp pela Cloud API), `e1dc55f` (2023-09-06, opt-in de WhatsApp no cadastro), `16d93d2` (2023-09-12, WhatsApp como principal com fallback para SMS), `5b4aca3` (2023-12-05, remove o canal de e-mail).
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`, `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`.
- Rastros: `contexto/slack/geral.md` (2023-09-12); `contexto/slack/arquitetura.md` (2020-03-10).
