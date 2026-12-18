# Banco de dados, Auth, RLS e Storage

## Identidade e baseline

O Supabase original é Mailing, ref kcixoybbxcogpqlgeaoi. Recuperação funcional local encerrada em 24/11/2026, não reconstruir por conveniência. Na [evidência de encerramento](https://github.com/tuliust/eventosinvestrs/blob/4fc0f0189344a3cca6699ea9f1baddd5afdfaf43/ENCERRAMENTO_RECUPERACAO_2026-11-24.md), 41 migrations Git e 41 no histórico remoto coincidiam. Não confundir correspondência histórica com verificação viva. Em 10–11/12, a auditoria focal confirmou o banco ativo e as 41 versões remotas; o laboratório separado reproduziu o schema original. A evolução local foi preservada no fechamento do laboratório de 11/12; não integra esta base versionada nem foi aplicada ao Mailing. A organização não autoriza reaplicar SQL ou reiniciar serviços. Não divulgar resultados sensíveis; consultar evidência privada e o [guia de continuidade](consolidacao/GUIA_CANONICO.md).

## Domínios do schema

| Domínio | Estruturas observadas no código/migrations |
|---|---|
| Identidade | profiles, Auth, status ativo e papel |
| Relacionamento | contacts, organizations, segments, subsegments, contact_segmentations |
| Eventos | events, event_invites, event_registrations, event_attendances; público e detalhes |
| Mailing | mailing_lists, mailing_list_contacts |
| Configurações | app_settings, user_preferences, import_templates, audit_logs |
| Conteúdo | welcome_guide_documents, bucket welcome-guide-media |

Esta tabela é mapa funcional, não inventário integral do schema remoto. [API principal](../src/lib/api.ts), [migrations versionadas](../supabase/migrations) e [configurações](configuracoes-persistencia.md) permitem conferir nomes e definições.

## Regras de persistência

- Contatos e organizações têm identidade própria; e-mail não deve ser primary key. Preservar unicidade e relacionamentos de domínio sem merge automático por nome.
- Importações Luma preservam campos customizados e linha original no registro da inscrição; distinguir informação de evento e cadastro permanente.
- Check-in e reversão usam RPCs dedicadas; fluxo offline usa chave de idempotência. Ver [contrato de eventos](EVENTOS_E_CHECKIN.md).
- Configurações globais requerem retorno da linha persistida e releitura comparativa. Falha não é sucesso.
- O contrato operacional usa admin para perfis expressamente autorizados; receptionist é reservado. Não reaplicar regras históricas de normalização de usuários. O provisionamento deve seguir autorização explícita e menor privilégio, com validação dos defaults, trigger, grants, RLS e fluxo administrativo antes de release.
- RLS e funções server-side devem garantir autorização, independentes dos guards de interface; validar por papel e teste negativo em laboratório. O guia público tem regras próprias de publicação e mídia, não ampliar acesso às tabelas de relacionamento.

## Migrations, recuperação e backup

A base técnica auditada contém 41 migrations, incluindo schema inicial, taxonomia, auditoria, mailing, check-in offline, hardening e CMS do guia. Scripts históricos são evidência, não comandos de retomada. Não executar db reset, db push, seed, repair ou importações no banco recuperado. Antes de eventual evolução, comparar catálogo, histórico, dependências e backup/restore isolado. Guardar artefatos de banco, Auth, Storage, Git e configuração separadamente em destino privado; não publicar dados ou dumps. Consulte [segurança](SEGURANCA_E_PRIVACIDADE.md) e [desenvolvimento](GUIA_DESENVOLVIMENTO.md).
