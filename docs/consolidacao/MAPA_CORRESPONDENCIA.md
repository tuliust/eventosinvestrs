# Mapa de fontes e preservação

30/11/2026 — 14 versões conferidas contra os blobs Git das árvores de origem. Nenhum documento histórico removido. SHA abaixo é identificador de blob Git, não checksum SHA-256 nem prova de backup restaurável.

| Origem imutável | Blob Git |
|---|---|
| [AGENTS.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/AGENTS.md) | `753cd5fed7c5c7ac1c82aca95ba765bc6920ed60` |
| [CLAUDE.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/CLAUDE.md) | `43c994c2d3617f947bcb5adf1933e21dabe46bb5` |
| [README.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/README.md) | `7dcc81cf6efd6789ad82dded7bf39b092c6c8906` |
| [RECOVERY.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/RECOVERY.md) | `7b5651be8c37dff70e74c068d8d1cad8dfc4ca3b` |
| [STATUS_E_CONTINUIDADE.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/STATUS_E_CONTINUIDADE.md) | `837083bba960067d646bfa2484ff65eeba664176` |
| [docs/configuracoes-persistencia.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/docs/configuracoes-persistencia.md) | `b1dbe2ecfc158a28f968b160ca557ad7158b7e34` |
| [docs/github-governance.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/docs/github-governance.md) | `76c37fe28616dd4c31f794921cdbeb67ee476193` |
| [docs/integrations.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/docs/integrations.md) | `7fc37a4773a1a5bd8ba5695a9b01f7c7140abafb` |
| [src/imports/pasted_text/invest-rs-app-spec.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/src/imports/pasted_text/invest-rs-app-spec.md) | `a8ce4b47d63880a5990078f7ec721caca2f68dfb` |
| [supabase/functions/admin-settings/README.md](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/supabase/functions/admin-settings/README.md) | `c24b9f9a3911c1d68e9fc48751944d6497b57b57` |
| [ENCERRAMENTO_RECUPERACAO_2026-11-24.md](https://github.com/tuliust/eventosinvestrs/blob/4fc0f0189344a3cca6699ea9f1baddd5afdfaf43/ENCERRAMENTO_RECUPERACAO_2026-11-24.md) | `54b7e99ba6bd91efad5f48202717dd2af144c8a0` |
| [RELATORIO_DE_RETOMADA_2026-11-23.md](https://github.com/tuliust/eventosinvestrs/blob/4fc0f0189344a3cca6699ea9f1baddd5afdfaf43/RELATORIO_DE_RETOMADA_2026-11-23.md) | `985f5c22e95588a551d0ca358b8089dc38f3cde3` |
| [STATUS_E_CONTINUIDADE.md](https://github.com/tuliust/eventosinvestrs/blob/4fc0f0189344a3cca6699ea9f1baddd5afdfaf43/STATUS_E_CONTINUIDADE.md) | `294934ddc5c92f5c106343e84b67f25e8741133e` |
| [docs/sql/preview-isolado.md](https://github.com/tuliust/eventosinvestrs/blob/6b40f07f7231965149780137a2a91e30a8110c05/docs/sql/preview-isolado.md) | `69b366a655d4bf3d5244d5d37e01f7e16a1a9ea7` |

## Destinos temáticos e divergências

| Origem | Destino vigente | Tratamento |
|---|---|---|
| README / especificação inicial | [Produto](../PRODUTO_E_ESTRATEGIA.md), [arquitetura](../ARQUITETURA_TECNICA.md), [design](../DESIGN_SYSTEM.md) | Requisitos separados de código observado; dispositivo e tokens históricos comparados com CSS |
| Especificação, API, importadores | [Contatos e mailing](../CONTATOS_MAILING_E_SEGMENTACAO.md), [eventos e check-in](../EVENTOS_E_CHECKIN.md) | Matching seguro, campos variáveis, offline e idempotência; não presumir atomicidade do lote |
| RECOVERY, STATUS antigo, encerramento de 24/11 | [Histórico](../historico/HISTORICO_DO_PROJETO.md), [banco](../BANCO_DE_DADOS.md), [desenvolvimento](../GUIA_DESENVOLVIMENTO.md) | Estado de backend perdido/demo superado; recuperação local encerrada; produção não homologada |
| AGENTS / CLAUDE | [Índice permanente](../README.md), [AGENTS](../../AGENTS.md) | Instrução Figma Make não vigente; servidor não presumido; CLAUDE aponta AGENTS |
| Configurações / contrato admin-settings | [Guia e administração](../GUIA_BOAS_VINDAS_E_ADMIN.md), [persistência](../configuracoes-persistencia.md) | Confirmação/releitura e QA isolado |
| Integrações | [Beehiiv](../integrations.md), [segurança](../SEGURANCA_E_PRIVACIDADE.md) | Integração opcional existente no contrato, não envio real homologado; preservar opt-out |
| Governança / preview isolado | [Governança Git](../github-governance.md), [desenvolvimento](../GUIA_DESENVOLVIMENTO.md), [roadmap](ROADMAP.md) | Diferenciar CI técnico, documentação, release e homologação; preservar domínio bemvindo |

## Auditoria da reorganização — 30/11/2026

A árvore de referência contém 15 Markdown, incluindo guias de agentes, especificação histórica e núcleo de continuidade. Foram consultados os documentos ativos, o relato de encerramento e o contrato de preview por SHA, e feita leitura focalizada de package.json, App, main, CSS, APIs de dados, Luma, offline, mailing, configurações, workspace e guia, além da migration de papel e workflow CI. A consolidação cria índice e documentos temáticos, preserva fontes existentes e identifica explicitamente as antigas instruções superadas. Não foi certificado todo o código, todas as linhas das fontes, schema remoto, execução de integrações ou equivalência semântica integral. O mapa original de 14 blobs permanece preservado; não afirmar SHA-256 dos bytes sem cálculo. Links externos/âncoras, backup privado definitivo, integração e homologação são etapas distintas.
