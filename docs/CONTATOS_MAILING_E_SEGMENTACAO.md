# Contatos, organizações, mailing e segmentações

## Contratos de domínio

Contato é pessoa; organização é entidade institucional. Identificadores UUID, nunca e-mail como chave primária. Campos de contato: nome, cargo, senioridade, e-mails, telefones, organização, localização, relacionamento, origem e comunicação. Tipo de organização não é setor econômico. A taxonomia inicial prevê doze setores oficiais e subsetores; usar catálogo persistido, não inventar valores nem sobrescrever classificações. O cadastro incompleto deve ser identificável e reconciliado posteriormente.

## Importação

A [especificação original](../src/imports/pasted_text/invest-rs-app-spec.md) exige arquivo, preview, mapeamento, validação, deduplicação e confirmação. Campos variáveis não autorizam descarte automático. [contactImportApi](../src/lib/contactImportApi.ts) define preview, resolução de correspondências e modos fill_missing/overwrite, invocando import-contacts; a organização dispõe de [API específica](../src/lib/organizationImportApi.ts). Não presumir atomicidade do lote sem teste; reconciliar registros e auditoria antes de reexecutar falha parcial. Nunca usar planilha real para ensaios.

Matching: normalizar e-mail e telefone, revisar nome+organização e semelhanças; nunca mesclar só por nome. Mudanças de organização e taxonomia devem preservar vínculos, campos existentes e histórico. Testar ambiguidades, dados incompletos, rejeição, duplicidade, falha intermediária e nova tentativa em fixtures.

## Mailing e segmentação

[mailingApi](../src/lib/mailingApi.ts) lê mailing_lists e vínculos, salva por RPC save_mailing_list; a remoção de lista é operação mutável. [Filtros](../src/lib/mailingFilter.ts), [dados de mailing](../src/lib/mailingDataApi.ts) e [catálogo](../src/lib/segmentationsCatalogApi.ts) concentram regras especializadas. Segmentação, público selecionado, convite, inscrição e presença não são o mesmo conceito. Respeitar impedimentos de comunicação, descadastro e elegibilidade; registrar envio manual ou integração conforme [contrato Beehiiv](integrations.md). Não executar sincronizações, criar campanha ou enviar mensagens durante QA documental.

Regras de eventos e importação Luma são detalhadas em [Eventos e check-in](EVENTOS_E_CHECKIN.md). A presença de API não comprova importação real, cobertura integral de XLSX ou todos os critérios de aceite.
