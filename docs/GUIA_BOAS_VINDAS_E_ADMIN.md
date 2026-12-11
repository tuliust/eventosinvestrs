# Guia de Boas-vindas e administração

## Guia público e CMS

A experiência de boas-vindas compartilha a mesma aplicação e Supabase. O subdomínio bemvindo.eventosinvestrs.com.br e /bemvindo direcionam ao guia; /admin no subdomínio ou /bemvindo/admin na aplicação abre a administração. Não criar fork/backend independente. O template está em [public/welcome-guide-template.html](../public/welcome-guide-template.html). [welcomeGuide.ts](../src/welcome/welcomeGuide.ts) inspeciona template, normaliza conteúdo, ordena páginas, aplica overrides e sanitiza conteúdo rico; lê documento draft ou published, salva rascunho, publica e envia mídia no bucket welcome-guide-media. Verificar as permissões efetivas e o consumo público do publicado, não assumir QA aprovado por inspeção.

Preservar conteúdo publicado, mídia e domínio existente. Testar edição, preview, ordem, upload, publicação, rascunho não exposto, falha e rollback somente em ambiente isolado. Nunca publicar alteração editorial real durante teste.

## Administração da plataforma

[settingsApi](../src/lib/settingsApi.ts) lê app_settings, preferências do usuário, usuários, templates e auditoria; usa admin-settings, admin-users e admin-maintenance para operações administrativas. Convites e recuperação podem produzir efeitos reais, manutenção pode alterar dados. O código de admin-users tem fluxos administrativos de convite e atualização de acesso; sua existência não comprova que grants, execução e autorização efetiva estejam homologados. Validar em ambiente isolado antes de usar; provisionamento deve exigir aprovação explícita. Não executar durante auditoria documental.

A fonte especializada [persistência](configuracoes-persistencia.md) e [contrato admin-settings](../supabase/functions/admin-settings/README.md) exigem confirmação server-side e releitura do patch. Campos versionados incluem parâmetros de evento, capacidade, walk-in, duplicidade, reversão, feedback e atualização. Preferências individuais não são configurações globais. Verificar status admin ativo, campos permitidos, falhas e auditoria. Candidato de correção de administração em PR separada precisa de validação e integração próprias.

A [segurança](SEGURANCA_E_PRIVACIDADE.md) define limites de acesso. A revisão não autoriza envios, alteração de conta, manutenção, limpeza, publicação ou migração.
