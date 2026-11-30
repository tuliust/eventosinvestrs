# Segurança, autorização e privacidade

Dados do CRM, mailing, eventos, inscrições e registros de presença são informações pessoais e institucionais. O repositório é público: não inserir contatos, CSV/XLSX, logs pessoais, dumps, credenciais, tokens ou detalhes novos de vulnerabilidades. Evidências privadas permanecem na gestão autorizada.

## Autorização

- Login Supabase Auth e perfil ativo; admin é papel operacional vigente. Receptionist é reservado até decisão formal. Guard da SPA é navegação, não controle de acesso ao banco.
- RLS, funções e Edge Functions devem verificar autorização e negar acessos indevidos. Revalidar por papel em laboratório; não revogar privilégios indiscriminadamente nem alterar banco para documentação.
- Chaves públicas/publishable são diferentes de service-role/segredos. Nunca prefixar segredos de backend com VITE_. Credenciais Beehiiv permanecem server-side; nenhum teste deve enviar comunicação real.
- Guia público, CMS e dados privados têm escopos distintos; testar acesso ao publicado, rascunhos e administração sem ampliar visibilidade.
- Dispositivo de recepção: proteger dados locais e filas IndexedDB, testar logout, troca de usuário, perda de conexão e descarte/retenção autorizados. Não presumir que cache é anônimo.

## LGPD e comunicação

Preservar minimização, finalidade, correção de dados, elegibilidade e descadastro. Não reativar automaticamente contatos descadastrados; distinguir comunicação registrada manualmente e envio confirmado pelo provedor. A política de retenção e acesso precisa de decisão institucional, não inventar prazo nesta revisão. [Integrações](integrations.md) e [mailing](CONTATOS_MAILING_E_SEGMENTACAO.md) são fontes operacionais especializadas.

## Evidência e autorização

Testar somente contas e fixtures sintéticas em ambiente separado, sem secrets ou dados reais. Backup e restauração exigem escopo e autorização próprios; nunca restaurar sobre produção como teste. Não executar ferramentas administrativas de manutenção, check-in real, convites, recuperação, disparo externo, migrations ou ajuste de domínios como parte desta frente. Resultado de build/HTTP/READY não demonstra segurança ou homologação. Registrar achados sensíveis em ambiente privado.
