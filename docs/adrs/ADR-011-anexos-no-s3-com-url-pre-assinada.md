# ADR-011: Anexos no S3, com download por URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Data sustentada por:** discussão de 2021-08-10 no `contexto/slack/arquitetura.md`; commit `72295a3` (2021-08-10)
- **Decisores:** Rafael Lima, com Thiago Fonseca e Juliana Prado
- **Relações:** depends on [ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md); relates to [ADR-012](ADR-012-sessoes-no-redis.md)

## Contexto e problema

Os exames e documentos enviados pela recepção ficavam no disco local do servidor (pasta `anexos` dentro de `storage/app`), e o download passava pelo Laravel. Quando a segunda instância da aplicação entrou atrás do balanceador ([ADR-010](ADR-010-migracao-da-infraestrutura-para-a-aws.md)), o upload caía numa instância e o download na outra: "o anexo sumiu", com 404 intermitente (Slack, 2021-08-10). A segunda instância foi retirada até resolver.

## Opções consideradas

1. Voltar para uma instância só — usado como paliativo no mesmo dia.
2. Guardar os anexos no S3 e entregar o download por URL pré-assinada.
3. Needs Input: as fontes não registram outras opções (disco compartilhado entre instâncias, afinidade de sessão no balanceador).

## Decisão

Opção 2: "anexos vão pro S3. download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos. o arquivo nunca fica público" (Rafael). O bucket foi criado com bloqueio de acesso público e criptografia, e a aplicação usa uma role só com put/get nele (Thiago). Os cerca de 41 mil arquivos existentes foram copiados com um comando próprio e apagados do disco local depois da conferência (2021-08-18 e 2021-08-19).

## Consequências

### Positivas

- A aplicação deixa de guardar arquivo no disco, e as duas instâncias voltaram ao balanceador (2021-08-18).
- O arquivo não é público: o painel confere o login e redireciona para uma URL válida por 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS`).
- No desenvolvimento há um S3 local no compose (`72295a3`, com MinIO; hoje o serviço `s3` usa a imagem s3mock da Adobe).

### Negativas

- Quem tem a URL pré-assinada consegue baixar o arquivo até ela expirar, sem passar de novo pelo login.
- Dependência de um serviço externo e de credenciais de acesso ao bucket.

## Needs Input

- Needs Input: se outras formas de compartilhar arquivos entre instâncias foram avaliadas antes de escolher o S3.

## Evidências

- Commits: `72295a3` (2021-08-10, disco S3 e S3 local no compose), `1eec607` (2021-08-11, anexos no S3 com URL temporária), `220dd2e` (2021-08-12, comando para migrar os anexos locais), `d7a7363` (2022-08-09, remove o comando de migração já executado).
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `app/Console/Commands/MigrarAnexosParaS3.php` (removido em `d7a7363`).
- Rastros: `contexto/slack/arquitetura.md` (2021-08-10 a 2021-08-19); `docs/ARQUITETURA.md` (seção "Anexos", estado anterior).
