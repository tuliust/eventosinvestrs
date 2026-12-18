# Eventos Invest RS — índice canônico e instruções permanentes

**Revisão documental: 11/12/2026.** Base técnica auditada: `96b01fe85b4713f5c240519f585b34fe10be4b7c`; checkpoint Git/Windows posterior: `50e6614`, exclusivamente documental. Não repetir a auditoria para igualar essas referências. O [guia de continuidade](consolidacao/GUIA_CANONICO.md) concentra o estado operacional datado. O [histórico](historico/README.md) preserva os checkpoints anteriores; os documentos temáticos não devem duplicar o estado operacional.

| Documento | Responsabilidade exclusiva |
|---|---|
| [Produto e estratégia](PRODUTO_E_ESTRATEGIA.md) | Escopo, objetivos, perfis e critérios de produto |
| [Arquitetura técnica](ARQUITETURA_TECNICA.md) | Codebase, rotas, runtimes, infraestrutura |
| [Design system](DESIGN_SYSTEM.md) | Identidade, UX tablet-first, acessibilidade |
| [Banco de dados](BANCO_DE_DADOS.md) | Schema, migrations, dados, Auth/RLS/Storage |
| [Contatos, mailing e segmentação](CONTATOS_MAILING_E_SEGMENTACAO.md) | Relacionamento, organizações, importações, listas |
| [Eventos e check-in](EVENTOS_E_CHECKIN.md) | Workspace, inscrições, Luma, presença, métricas, offline |
| [Guia e administração](GUIA_BOAS_VINDAS_E_ADMIN.md) | CMS, configurações, administração |
| [Integrações](integrations.md) | Beehiiv e regras de comunicação |
| [Segurança e privacidade](SEGURANCA_E_PRIVACIDADE.md) | Autorização, dados e limites operacionais |
| [Desenvolvimento e QA](GUIA_DESENVOLVIMENTO.md) | Retomada, laboratório, testes, release e rollback |
| [Governança Git](github-governance.md) | Fluxo de branches e revisão |
| [Roadmap](consolidacao/ROADMAP.md) | Pendências e ordem de trabalho |
| [Histórico](historico/README.md) e [auditoria](consolidacao/MAPA_CORRESPONDENCIA.md) | Originais, decisões superadas e rastreabilidade |

Referências especializadas: [persistência de configurações](configuracoes-persistencia.md), [contrato da função admin-settings](../supabase/functions/admin-settings/README.md), [retomada](consolidacao/GUIA_CANONICO.md), [matriz operacional](consolidacao/CONTRATO_OPERACIONAL.md).

## Fontes de verdade e continuidade

Decisões aprovadas definem requisitos, código versionado demonstra implementação, catálogo efetivo demonstra estado do banco, deployment e QA são evidências distintas. A gestão privada PROJETOS 2027 contém os IDs vivos; roadmap é retrato datado. Separar requisito, proposta, código observado, estado observado, relato do responsável, teste sintético, teste funcional e homologação. Em divergências registrar data, SHA, fonte e limite. Não confundir READY, mock, build ou HTTP 200 com homologação.

## Instruções permanentes

Trabalhar exclusivamente em tuliust/eventosinvestrs. Ler este índice e os documentos temáticos relevantes, conferir Git, SHA, ambiente e escopo. Plataforma e Guia de Boas-vindas compartilham codebase e backend; preservar ambos. Recuperação local já encerrada, demo-case removida: não criar novo banco para substituir o original, importar mocks ou reaplicar migrations. Não imprimir segredos, mailing, arquivos de importação ou dados pessoais. Operações de check-in, convites, importações, administração e comunicação externa têm efeitos; QA somente sintético e isolado. Não acionar CI ou deploy apenas por documentação; verificar gatilhos, vínculo Git/Vercel e autorização antes de criar branch ou PR. A abertura de PR aciona o CI atual. Usar conectores e VS Code manual quando necessário; não depender de Codex nem pressupor servidor de desenvolvimento aberto.

Atualizar apenas o documento responsável por cada assunto, registrar decisões superadas no histórico, preservar originais e evidências. Não criar novos guias mestres redundantes. Registrar resultado e limites por ID no controle privado.

### Abertura de uma frente

> Frente: [objetivo]. Identificar SHA e ambiente, consultar os documentos temáticos e evidências. Delimitar requisitos, implementação, divergências, riscos, escopo, critérios de aceite e operação autorizada.

### Encerramento de uma frente

> Conferir diff, SHA, testes efetivamente realizados e limites. Atualizar documentação canônica, roadmap e IDs pertinentes, preservar histórico. Distinguir candidato, integração, release e homologação; informar próxima ação concreta.
