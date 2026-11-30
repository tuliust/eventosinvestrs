# Invest RS — Plataforma de Eventos — guia de continuidade

**30/11/2026.** Base: main `43d6bf39f66d152bf57abbb256565061a4cf56e7`. Recuperação local encerrada em 24/11/2026, com banco original. Não reabrir recuperação ou recriar dados. Produção e domínio principal devem ser homologados separadamente.

## Fontes por assunto
- [Produto e execução](../../README.md), [especificação de produto](../../src/imports/pasted_text/invest-rs-app-spec.md).
- [Recuperação](../../RECOVERY.md) e [status histórico](../../STATUS_E_CONTINUIDADE.md): retratos datados, não procedimento para substituir a base.
- [Integrações](../integrations.md), [persistência de configurações](../configuracoes-persistencia.md), [contrato admin-settings](../../supabase/functions/admin-settings/README.md).
- [Governança](../github-governance.md), [orientação técnica](../../AGENTS.md).

## Continuidade
O sistema de eventos e o Guia de Boas-vindas compartilham a mesma codebase; não criar fork ou backend independente para o guia. Verificar Git, ambiente, configuração e autorização antes de operar; preservar a publicação existente. Usar instância isolada e dados sintéticos para testes de escrita e integrações. Código e schema efetivo prevalecem sobre documentos históricos; não executar migrations, seeds ou importações automaticamente. A revisão documental não autoriza publicação.

[Contrato operacional](CONTRATO_OPERACIONAL.md) · [Roadmap](ROADMAP.md) · [Mapa de fontes](MAPA_CORRESPONDENCIA.md).
