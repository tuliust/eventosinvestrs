# Roadmap operacional

**Corte: 11/12/2026.** Estado detalhado e evidências sensíveis permanecem na gestão privada. O [guia de continuidade](GUIA_CANONICO.md) contém a fotografia técnica.

## Prioridade organizacional vigente

A main `50e6614` foi reconciliada após o fechamento da rodada técnica local. Priorizar documentos responsáveis, referências dos backups existentes e classificação de materiais; preservar fontes históricas, laboratório e domínios. A próxima intervenção técnica exige autorização própria. Não reabrir QA, CI ou publicação apenas por organização, nem retomar limpeza.

## Backlog técnico diferido (sob demanda autorizada)

| Ordem | Frente | Situação / critério |
|---|---|---|
| 1 | Documentação canônica | Revisar diff e referências, preservar originais; integração sujeita aos gates de governança |
| 2 | Qualidade automatizada | 50 testes aprovados na base auditada; manter distinção entre mock e backend real |
| 3 | Segurança e autorização | Rodada local encerrada com evidências preservadas; regressões complementares e revisão privada exigem frente autorizada antes de release |
| 4 | Banco e integrações | Testar Auth, RPC, persistência, check-in concorrente, Storage, CMS e Edge Functions com fixtures; sem efeitos externos |
| 5 | Preview independente | Validar backend isolado, SHA, runtime, proteção e rollback; não usar Mailing real |
| 6 | Domínio e release | Planejar regularização do domínio principal, preservar Guia público; aprovação específica antes de qualquer mudança |
| 7 | Encerramento | Reconciliar evidências e lacunas de backup, sem gerar novos artefatos não autorizados |

A recuperação de 24/11 não deve ser reaberta. READY, HTTP 200, build e testes mock não constituem homologação integral. A [versão anterior do roadmap](https://github.com/tuliust/eventosinvestrs/blob/96b01fe85b4713f5c240519f585b34fe10be4b7c/docs/consolidacao/ROADMAP.md) preserva o planejamento histórico. Ver [contrato operacional](CONTRATO_OPERACIONAL.md) e [governança Git](../github-governance.md).
