# Invest RS — Guia de continuidade

**Corte operacional: 11/12/2026.** Base auditada do código: `96b01fe85b4713f5c240519f585b34fe10be4b7c`. Esta fotografia não certifica o estado futuro dos serviços. A [documentação por assunto](../README.md) define as responsabilidades e o [roadmap](ROADMAP.md) registra os próximos gates.

## Estado observado

| Frente | Evidência no corte | Limite |
|---|---|---|
| Recuperação | Encerrada em 24/11/2026 | Não repetir reconstrução |
| GitHub e Windows | main `96b01fe`, sincronizados no preflight de QA | Revalidar antes de operar |
| Legado | Vercel `eventos`, origem histórica `8613028`; Guia público HTTP 200 no teste de 10/12 | Não equivale a homologação da plataforma principal |
| Domínio principal | Apex e www responderam HTTP 404 em 10/12 | Regularização depende de autorização |
| Preview 2027 | Deployment READY em `43d6bf3`, acesso protegido; sem backend efetivo configurado no build inspecionado | 16 commits atrás da base auditada; não conectar ao Mailing real |
| Banco original | Ativo no diagnóstico; 41 versões de migration conferidas | Não declarar equivalência semântica integral |
| QA automatizado | Typecheck, lint e build aprovados; 34 Vitest + 16 Playwright com backend mock; auditorias de dependências sem vulnerabilidades conhecidas | Não equivale a homologação integral |
| QA PostgreSQL | Schema original exercitado com dados sintéticos; testes de autorização e evolução experimental em andamento | Alterações de laboratório não integram a main nem constituem release |

## Continuidade

Preservar o Mailing original, os domínios e a publicação de Boas-vindas. Não criar fork ou backend independente para o guia. A experiência compartilha a codebase; os ambientes de publicação não são intercambiáveis.

Consultar a documentação privada para o ponto exato de retomada, evidências de segurança, procedimentos experimentais e decisões de autorização. Não reproduzir dados pessoais, achados sensíveis, configurações privadas ou logs neste repositório público. O diagnóstico e a correção de um ambiente não autorizam publicar ou modificar outro.

Antes de agir, conferir SHA, diretório, ambiente, escopo e autorização. Não repetir testes aprovados por conveniência, executar migrations remotas, importar dados reais, criar backups ou recursos pagos sem autorização. Usar [desenvolvimento e QA](../GUIA_DESENVOLVIMENTO.md) e [contrato operacional](CONTRATO_OPERACIONAL.md).

## Histórico

Os checkpoints de 30/11, 08/12 e 10/12 estão preservados na [versão anterior deste guia](https://github.com/tuliust/eventosinvestrs/blob/96b01fe85b4713f5c240519f585b34fe10be4b7c/docs/consolidacao/GUIA_CANONICO.md) e no [histórico consolidado](../historico/HISTORICO_DO_PROJETO.md). Os registros de worktrees, arquivo documental e bundles não comprovam cobertura do HEAD atual. Preservar os artefatos existentes; não limpar automaticamente.

[Mapa de fontes](MAPA_CORRESPONDENCIA.md) · [Roadmap](ROADMAP.md) · [Issue técnica #2](https://github.com/tuliust/eventosinvestrs/issues/2).
