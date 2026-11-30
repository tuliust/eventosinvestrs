# Contrato operacional

**30/11/2026 — preparação documental, não homologação.**

## Regras de negócio
A recuperação original está encerrada. Contatos, organizações, segmentação, eventos, inscrições, mailing e relatórios devem preservar integridade e autoria. O papel receptionist é reservado segundo o contrato do README; não ativar sem decisão formal. Configuração administrativa exige confirmação da gravação e releitura; falha não deve sinalizar sucesso. Check-in e reversão exigem autorização e idempotência. Beehiiv deve respeitar elegibilidade e consentimento; não executar envios ou operações reais em QA.

## Matriz de aceite (não executada nesta revisão)

| Fluxo | Critério |
|---|---|
| Login | Autorização efetiva no backend e rejeição de acesso indevido |
| Contatos e importação | Validação, duplicidade, atomicidade e falha sem perda |
| Eventos e inscrições | CRUD e relatórios sintéticos, controle de papéis |
| Check-in | Retry idempotente, interrupção, concorrência e reversão |
| Mailing | Rascunho, destinatários elegíveis e falha de provedor em mock |
| Guia | Páginas públicas e CMS, preservação do ambiente publicado |
| Preview/release | Backend isolado, SHA e runtime corretos, domínio e rollback |

Detalhes sensíveis e evidências de laboratório ficam na gestão privada. Ver [integrações](../integrations.md).
