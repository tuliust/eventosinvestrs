# Invest RS — Plataforma de Eventos

Comece pelo [índice canônico e instruções permanentes](docs/README.md). Consulte [produto](docs/PRODUTO_E_ESTRATEGIA.md), [arquitetura](docs/ARQUITETURA_TECNICA.md), [banco](docs/BANCO_DE_DADOS.md), [segurança](docs/SEGURANCA_E_PRIVACIDADE.md), [desenvolvimento](docs/GUIA_DESENVOLVIMENTO.md) e [roadmap](docs/consolidacao/ROADMAP.md). [Histórico](docs/historico/README.md) e [auditoria](docs/consolidacao/MAPA_CORRESPONDENCIA.md) preservam os originais.

Aplicação React/TypeScript para gestão de eventos, contatos, inscrições e check-in da Invest RS.

## Executar o projeto

1. Instale as dependências com o lockfile versionado:

   ```bash
   pnpm install --frozen-lockfile
   ```

2. Copie `.env.example` para `.env.local` e preencha os dados exibidos em **Supabase → Connect → App Frameworks**:

   ```env
   VITE_SUPABASE_URL=https://seu-projeto.supabase.co
   VITE_SUPABASE_PUBLISHABLE_KEY=
   ```

3. Inicie o Vite:

   ```bash
   pnpm dev
   ```

## Qualidade e testes

Antes de abrir ou atualizar um Pull Request, execute:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

Para os fluxos críticos de navegador:

```bash
pnpm exec playwright install chromium
pnpm test:e2e
```

A suíte E2E usa um backend Supabase sintético interceptado pelo Playwright. Nenhuma credencial real ou dado pessoal é necessário para os testes.

O workflow `.github/workflows/ci.yml` está versionado e pode ser acionado por PR e push na main. Nesta frente documental, não acionar CI nem deploy; executar verificações de runtime somente em ambiente autorizado e registrar resultados. A instalação usa `pnpm install --frozen-lockfile`, e o `pnpm-lock.yaml` deve permanecer sincronizado com o `package.json`. Consulte `docs/github-governance.md` para o fluxo de branches, revisão e proteção recomendada da `main`.

## Preparar o Supabase — somente ambiente novo e isolado

**A recuperação do banco original foi encerrada em 24/11/2026.** Não executar os comandos de bootstrap, push ou seed abaixo no banco recuperado. Para retomar, use configuração existente validada e preserve os dados.

As migrations em `supabase/migrations` criam as tabelas, funções atômicas de check-in, índices contra duplicidade e políticas RLS. O arquivo `supabase/seed.sql` usa apenas dados sintéticos para desenvolvimento; contatos e inscrições reais devem ser importados diretamente na aplicação autenticada.

Com o Supabase CLI autenticado:

```bash
supabase link --project-ref SEU_PROJECT_REF
supabase db push --dry-run
supabase db push --include-seed
```

Depois da migration:

1. Crie ou convide os usuários autorizados pela área administrativa da plataforma ou pelo fluxo administrativo do Supabase.
2. No estágio atual do projeto, todos os usuários com acesso devem possuir `role = 'admin'`. O backend administrativo também força novos convites e alterações de acesso para `admin`.
3. Mantenha o cadastro público desativado. A aplicação oferece somente login, sem autoinscrição.

## Permissões

- `admin`: perfil operacional vigente, com leitura e gestão de eventos, contatos, organizações, inscrições, convites, check-in e configurações administrativas.
- `receptionist`: valor reservado no modelo para uma etapa futura; não deve ser atribuído a usuários enquanto esse nível de acesso não for implementado formalmente. Cenários desse papel podem permanecer apenas em fixtures sintéticas para preparar a futura matriz de permissões.
- `anon`: sem acesso às tabelas da aplicação.

O check-in e sua reversão passam pelas funções de banco correspondentes. O usuário é obtido da sessão do Supabase; o cliente não pode escolher quem realizou a operação.

## Domínios e recuperação

- Aplicação principal: `eventosinvestrs.com.br`
- Guia de boas-vindas: `bemvindo.eventosinvestrs.com.br` (mesma codebase, em `src/welcome/`)
- Supabase identificado: projeto `Mailing` (`kcixoybbxcogpqlgeaoi`)

Consulte `RECOVERY.md` para a rastreabilidade da reconstrução.

## Ciclo reduzido PROJETOS 2027 — checkpoint 05/12/2026

[Plano operacional vigente](https://github.com/tuliust/projetos2027-automation/blob/main/RETOMADA.md). Na base bbd17c3: instalação, typecheck, lint, 34 testes e build locais aprovados; audit produção 3/completo 32. Candidato final: react-router-dom 7.18.7, Vite 8.4.0, Vitest 4.1.12 e overrides transitivos dirigidos; pnpm lockfile resolvido e audit completo zero em sandbox sem scripts. Revalidar com pnpm 10.34.3, frozen-lockfile, auditorias, typecheck, lint, test e build. Supabase inativo e Vercel historicamente vinculada ao repositório legado; preservar página de boas-vindas e não alterar vínculo/domínios nem publicar sem preview, rollback e aceite. Não enviar convites reais. Main preservada.
