# Produto e estratégia

## Identidade e escopo

Plataforma interna institucional de eventos e relacionamento da Invest RS; não é landing page nem demonstração de portfólio. Fluxo de negócio: contato → organização → segmentação → evento → convite → inscrição → presença → histórico. O MVP original priorizou eventos e recepção, com expansão para CRM institucional. A [especificação inicial](../src/imports/pasted_text/invest-rs-app-spec.md) permanece fonte histórica de requisitos e não certifica o estado atual.

## Módulos

| Área | Finalidade | Evidência no baseline |
|---|---|---|
| Dashboard | Indicadores operacionais | Rota e página versionadas |
| Contatos e organizações | Cadastro, histórico e importação | Rotas próprias e módulos de importação |
| Mailing e segmentações | Listas, classificação e público | Páginas e APIs dedicadas |
| Eventos | Workspace, convidados, Luma, presença e relatórios | Oito abas no código |
| Configurações | Preferências, administração e regras | Rotas e funções dedicadas |
| Guia de Boas-vindas | Experiência pública e CMS | Entrada separada na mesma codebase |

Existência de rotas e APIs não confirma funcionamento do fluxo em produção. O [contrato operacional](consolidacao/CONTRATO_OPERACIONAL.md) estabelece critérios para homologação.

## Perfis e regras

- Administrador: papel operacional vigente; login sem cadastro público. O papel receptionist é reservado no schema, não habilitar como papel operacional por inferência. O modo recepção é experiência de interface, não autorização independente.
- Visitante do guia: acesso à experiência pública publicada, sem presumir acesso administrativo ou aos dados de eventos.
- Contato, organização, convite, inscrição e presença são entidades distintas. Capacidade de evento deve ser editável, não hardcoded. Público selecionado não equivale a convite enviado; confirmação não equivale a presença.
- A operação deve suportar identificação segura, busca por nome, empresa, e-mail ou telefone, cadastro rápido, não duplicidade e reversão auditável de presença.
- Priorização original: confiabilidade, velocidade, clareza, identidade institucional e evolução. Scoring e recomendação são requisitos de expansão a avaliar, não funcionalidades homologadas.

A situação de recuperação e publicação é descrita em [histórico](historico/HISTORICO_DO_PROJETO.md) e [roadmap](consolidacao/ROADMAP.md). Requisitos de importação, relacionamento e eventos têm fontes canônicas específicas; não replicar aqui os detalhes.
