# Contrato operacional

**Revisão documental: 11/12/2026 — critérios de aceite, não certificado de homologação.**

## Regras de negócio
A recuperação original está encerrada. Contatos, organizações, segmentação, eventos, inscrições, mailing e relatórios devem preservar integridade e autoria. O papel operacional vigente é admin; receptionist não deve ser ativado operacionalmente sem decisão formal. Provisionamento e ativação exigem autorização administrativa explícita; cadastro público deve permanecer desativado. Configuração administrativa exige confirmação da gravação e releitura; falha não deve sinalizar sucesso. Check-in e reversão exigem autorização e idempotência. Beehiiv deve respeitar elegibilidade e consentimento; não executar envios ou operações reais em QA.

## Matriz de aceite (critérios permanentes)

| Fluxo | Critério |
|---|---|
| Login | Autorização efetiva no backend, novo usuário sem acesso até aprovação, rejeição de acesso indevido e preservação de perfis existentes |
| Contatos e importação | Validação, duplicidade, atomicidade e falha sem perda |
| Eventos e inscrições | CRUD e relatórios sintéticos, controle de papéis |
| Check-in | Retry idempotente, interrupção, concorrência e reversão |
| Mailing | Rascunho, destinatários elegíveis e falha de provedor em mock |
| Guia | Páginas públicas e CMS, preservação do ambiente publicado |
| Preview/release | Backend isolado, SHA e runtime corretos, domínio e rollback |

Detalhes sensíveis e evidências de laboratório ficam na gestão privada. Ver [integrações](../integrations.md).
