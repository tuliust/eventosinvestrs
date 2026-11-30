# Roadmap operacional

30/11/2026 — estados e dependências individuais permanecem no controle operacional.

1. Prioridade Frente 01: validar a reorganização temática, referências, originais, manifesto SHA-256 das origens (14/14 conferidas), backup externo privado e adoção na main. INV-014 permanece em revisão até cumprimento dos critérios; integração técnica global INV-015 é independente.
2. Reconciliar infraestrutura, histórico de schema e contratos; não alterar dados durante diagnóstico.
3. Validar correções com dados sintéticos, mock de integrações e testes de autorização.
4. Homologar o preview independente, preservar o Guia de Boas-vindas e preparar rollback.
5. Integrar/publicar somente após gates; regularizar domínio principal e validar fluxos.
6. Certificar backup definitivo e relatório de encerramento.

Não considerar preview READY, leitura estática ou preparação documental como homologação. A recuperação funcional local está encerrada desde 24/11; não reabrir. PRs de recuperação e de correções técnicas continuam independentes. Conferir [issue #2](https://github.com/tuliust/eventosinvestrs/issues/2) e [guia de desenvolvimento](../GUIA_DESENVOLVIMENTO.md) antes de qualquer integração ou publicação. Não alterar o Guia de Boas-vindas por conveniência.
