# Histórico consolidado — Eventos Invest RS

- Setembro de 2026: especificação de CRM institucional com prioridade de eventos/check-in, tablet-first. Evento inicial da especificação é contexto histórico, não seed ou evento a recriar. Evolução das migrations para importações, taxonomia, mailing, administração, check-in idempotente e CMS de boas-vindas.
- 23/09/2026: reconstrução do snapshot de origem 8613028, recuperação de codebase e identificação do projeto Mailing. [RECOVERY](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/RECOVERY.md) registra o contexto anterior.
- 23/11/2026: relato de case visual e mock Playwright descrevia backend inacessível naquele momento; não é estado atual. [Relato original](https://github.com/tuliust/eventosinvestrs/blob/43d6bf39f66d152bf57abbb256565061a4cf56e7/STATUS_E_CONTINUIDADE.md).
- 24/11/2026: recuperação funcional local encerrada, banco original reconectado, demo-case removida. Build e sete grupos de leitura/login reportados aprovados; produção principal ainda não homologada. [Evidência de encerramento](https://github.com/tuliust/eventosinvestrs/blob/4fc0f0189344a3cca6699ea9f1baddd5afdfaf43/ENCERRAMENTO_RECUPERACAO_2026-11-24.md).
- 26/11/2026: critérios de [preview isolado](https://github.com/tuliust/eventosinvestrs/blob/6b40f07f7231965149780137a2a91e30a8110c05/docs/sql/preview-isolado.md).
- 30/11/2026: núcleo documental de continuidade preparado e depois reorganizado por tema, tomando SuaFamilia como modelo. Leitura focalizada do código e reconciliação de decisões históricas, sem QA funcional.

- 05/12/2026: [checkpoint de dependências e estabilização](https://github.com/tuliust/eventosinvestrs/blob/96b01fe85b4713f5c240519f585b34fe10be4b7c/README.md) preservado na revisão anterior do README; não usar seu estado de serviços como atual.
- 08–10/12/2026: [checkpoints organizacionais](https://github.com/tuliust/eventosinvestrs/blob/96b01fe85b4713f5c240519f585b34fe10be4b7c/docs/consolidacao/GUIA_CANONICO.md) registram sincronização, LFS, worktrees, arquivo documental e lacunas de cobertura de backup.
- 10–11/12/2026: auditoria focal da infraestrutura e QA automatizado (34 Vitest e 16 Playwright com mock); laboratório PostgreSQL isolado preparado, homologação funcional ainda em andamento. Evidências sensíveis ficam privadas.
- 11/12/2026: revisão editorial do índice, guia vigente, roadmap e documentos temáticos. Relatos RECOVERY e STATUS reduzidos a referências históricas por commit, sem descartar os originais.

A [auditoria e mapa de fontes](../consolidacao/MAPA_CORRESPONDENCIA.md) preserva versões imutáveis; o [roadmap](../consolidacao/ROADMAP.md) não substitui o controle operacional vivo.
