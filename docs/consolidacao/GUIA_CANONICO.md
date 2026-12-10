# Invest RS — Plataforma de Eventos — guia de continuidade

**30/11/2026.** Base: main `43d6bf39f66d152bf57abbb256565061a4cf56e7`. Recuperação local encerrada em 24/11/2026, com banco original. Não reabrir recuperação ou recriar dados. Produção e domínio principal devem ser homologados separadamente.

## Fontes por assunto

Consultar o [índice canônico e instruções permanentes](../README.md), que concentra responsabilidades temáticas, e o [histórico](../historico/README.md). Não replicar o índice neste guia.

## Continuidade
O sistema de eventos e o Guia de Boas-vindas compartilham a mesma codebase; não criar fork ou backend independente para o guia. Verificar Git, ambiente, configuração e autorização antes de operar; preservar a publicação existente. Usar instância isolada e dados sintéticos para testes de escrita e integrações. Código e schema efetivo prevalecem sobre documentos históricos; não executar migrations, seeds ou importações automaticamente. A revisão documental não autoriza publicação.

[Contrato operacional](CONTRATO_OPERACIONAL.md) · [Roadmap](ROADMAP.md) · [Mapa de fontes](MAPA_CORRESPONDENCIA.md).

## Checkpoint organizacional — 08/12/2026

- A main antes deste complemento estava em `2315ae1`; preview 2027 preservado em `43d6bf3` e site legado em `8613028` ligado a outro repositório. Não publicar para igualar SHAs. O vínculo efetivo de banco por deploy continua sem comprovação; o identificador genérico da configuração versionada não identifica o banco remoto. O Mailing original permanece inativo.
- Os bundles históricos e manifestos do corte de 25/11 não demonstram cobertura de `2315ae1`. Manter três branches com commits exclusivos e três candidatas sem exclusivos até revisão local, inclusive o PR #1 em rascunho.
- A decisão de publicação depende de build, lockfile e testes isolados das funções alteradas, sem importar dados reais. [Issue #5](https://github.com/tuliust/eventosinvestrs/issues/5#issuecomment-7527551198).

## Fechamento organizacional — 10/12/2026

Este checkpoint complementa e prevalece sobre pendências organizacionais datadas de 08/12. O corte refere-se à auditoria Windows, não a um novo deploy.

- Fast-forward local `2315ae1` → `9c2a791` concluído com Git LFS e hook post-merge preservados; árvore limpa no corte auditado. CI anterior de PR e main aprovado.
- Dois registros de worktree obsoletos removidos após validar caminhos ausentes, metadados e objetos alcançáveis. Um worktree principal permaneceu e refs não foram alteradas. Três branches candidatas verificadas e mantidas.
- ZIP documental e manifesto arquivados juntos e hashes conferidos. Nenhum bundle localizado na varredura local; históricos remotos confirmados por metadados, sem nova prova de cobertura de `9c2a791`.
- Preview 2027 e site legado são frentes distintas. Vínculo efetivo do banco e testes isolados ainda pendentes; não importar dados reais nem publicar para igualar SHAs.
- Novos bundles não autorizados nesta etapa. Preservar backups existentes e arquivos únicos. Não publicar nem alterar dados ou configuração apenas para integrar documentação.
