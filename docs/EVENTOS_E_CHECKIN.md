# Eventos, inscrições, Luma e check-in

## Workspace e métricas

[EventDetailPage](../src/pages/EventDetailPage.tsx) possui oito abas: Visão Geral, Público, Convidados, Luma, Check-in, Participantes, Comunicações e Relatório. Modo Recepção é ação dentro da página; editar informações depende do papel na interface. Capacidade deve ser configurável. Indicadores de público, convites, confirmações, presença, walk-in, novos contatos e no-show são distintos. [eventMetrics](../src/lib/eventMetrics.ts) calcula presença ativa, ausência e ocupação; antes do início usa confirmação como base de ocupação, depois usa presença ativa. Validar contagens e unicidade com cenários sintéticos.

## Luma

[Parser e matching](../src/lib/lumaImport.ts): CSV separado por vírgulas, campos entre aspas, BOM removido no cabeçalho, sugestões de mapeamento. Colunas desconhecidas mapeadas como customizadas, com exceções de colunas explicitamente ignoradas; linha original preservada em rawImportData. E-mail e telefone normalizados podem gerar correspondência segura; nome+empresa é possível correspondência e exige revisão. Inscrição construída associa contato apenas quando matching seguro; ID externo duplicado é filtrado pelo builder. Validar casos de colunas novas, ausentes, homônimos, status, conflitos e arquivos inválidos. Candidato de melhoria de importação em PR separada não é implementação desta baseline.

## Recepção e presença

| Situação | Regra de negócio |
|---|---|
| Confirmado no Luma | Identificar e registrar check-in |
| Convidado não confirmado | Registrar presença após identificação |
| Contato do mailing sem convite | Registrar presença sem falsificar convite |
| Novo participante | Buscar novamente antes de criar; cadastro mínimo e presença |
| Presença duplicada | Não criar outra presença ativa |
| Reversão | Confirmar, preservar autoria e histórico |

A fonte original exige operação confiável de cadastro e presença; não presumir transação única quando o fluxo usa operações distintas. [API principal](../src/lib/api.ts) contém check_in_event e undo_event_checkin; o servidor deve definir autoria conforme a sessão e regras de autorização. QR é alternativa de identificação, busca continua fluxo principal. Não simular sucesso quando servidor não confirma.

## Offline e sincronização

A especificação inicial tratava offline como opção; a versão inspecionada tem service worker, OfflineSyncManager, [armazenamento IndexedDB](../src/lib/offlineStore.ts) e [API de sincronização](../src/lib/offlineCheckinApi.ts). Operações vinculadas a usuário/evento, estados pending, syncing e failed, chave idempotente, RPC check_in_event_idempotent; a fila remove operação após confirmação, mantém falha para reconciliação. Walk-in pode resolver contato antes de registrar presença. Isso não demonstra atomicidade global, privacidade do cache ou confiabilidade em produção.

QA obrigatório: internet lenta/interrompida, retry, dois dispositivos concorrentes, sessão expirada, troca de usuário, logout, falha de persistência, reversão, atualização de indicadores, limpeza segura de cache e proteção dos dados locais. Usar apenas dados sintéticos e ambiente isolado. Não apagar fila pendente para esconder erro. O [contrato operacional](consolidacao/CONTRATO_OPERACIONAL.md) reúne critérios de aceite.
