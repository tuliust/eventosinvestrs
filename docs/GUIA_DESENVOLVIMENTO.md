# Desenvolvimento, retomada, QA e release

## Retomada

O [checkpoint de organização](consolidacao/GUIA_CANONICO.md) registra a main `50e6614` alinhada e a rodada de laboratório encerrada. Os comandos abaixo são referências para demanda futura autorizada, não etapas a repetir nesta organização. Preservar serviços QA parados, arquivos e evidências locais. Limpeza suspensa; não iniciar Docker, reinstalar dependências, executar testes, migrations ou publicar para confirmar um resultado já registrado.

A recuperação funcional local está encerrada desde 24/11/2026: build e sete grupos de navegação/login/leitura foram confirmados pelo responsável no banco original. Não reabrir recuperação, recriar demonstração ou copiar credenciais. Consultar [histórico](historico/HISTORICO_DO_PROJETO.md) e [issue de homologação #2](https://github.com/tuliust/eventosinvestrs/issues/2).

Antes de operar, verificar diretório, SHA, branch, status e referências remotas. Não descartar trabalho local. Em ambiente autorizado e isolado, scripts declarados no package.json:

```powershell
git status --short --branch
git fetch origin --no-prune --no-prune-tags
git rev-list --left-right --count main...origin/main
pnpm --version
node --version
```

Node 22 está no workflow versionado; pnpm 10.34.3 declarado. Node 24.22.1 e Supabase CLI 2.109.0 foram usados no laboratório Windows de 10–11/12. Conferir compatibilidade do executor antes de instalar dependências. Para teste em ambiente isolado, depois de verificar configuração e scripts:

```powershell
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm test
pnpm build
pnpm test:e2e
```

Playwright pode exigir instalação do Chromium; não instalar automaticamente durante revisão documental. E2E intercepta Supabase com fixtures; não confundir com homologação autenticada real. Não imprimir .env.local. VITE_SUPABASE_URL e VITE_SUPABASE_PUBLISHABLE_KEY são variáveis públicas de referência; não copiar configurações reais para laboratório. Não executar dev host em rede desnecessária.

## Isolamento do laboratório

Usar cópia temporária de arquivos versionados, sem .git, .env.local, vínculo remoto ou credenciais reais; não tratar a cópia como backup. Antes de iniciar serviços, conferir contexto Docker, volumes e portas do projeto; preservar outros projetos. Rede bridge ou binding declarado não garantem isolamento: verificar portas publicadas e contenção de tráfego. Usar loopback no frontend, fixtures sintéticas e integrações desativadas ou simuladas. Não reconectar a rede antes do encerramento confirmado. Consultar o procedimento privado vigente para comandos de banco; nunca usar --linked, db push, reset ou seed no original.

## Release

Em 24/11 o projeto Vercel legado eventos estava ligado a investrs2026/eventos, SHA 8613028, não à main recuperada. Subdomínio bemvindo verificado e disponível por HTTP; domínio principal não homologado/associado no registro histórico. Não inferir estado vivo a partir dessa fotografia. O preview isolado previsto deve ter acesso protegido, backend sintético, nenhum domínio de produção e nenhuma variável real. Ver [critérios históricos](https://github.com/tuliust/eventosinvestrs/blob/6b40f07f7231965149780137a2a91e30a8110c05/docs/sql/preview-isolado.md).

Antes de merge/deploy: reconciliar candidatos concorrentes, diff, testes, rollback, domínio, projeto Vercel e SHA. O CI versionado é acionado por PR e push na main; o vercel.json contém guardas para branches específicas, não para toda branch documental. Conferir o vínculo efetivo antes de criar novas refs. Não acionar CI nem deploy apenas por organização documental. Não alterar ligação Git ou domínios, especialmente bemvindo, sem homologação e autorização.

## Matriz de testes

O [contrato operacional](consolidacao/CONTRATO_OPERACIONAL.md) é a referência de aceite. Testar login/negação por papel, eventos/inscrições, check-in/reversão/duplicidade/offline, contatos e organização, matching Luma, mailing/consentimento, configuração com releitura, CMS do guia, privacidade, acessibilidade e responsividade. Distinguir inspeção estática, teste sintético, build, QA funcional e homologação. A rodada anterior em ambiente isolado aprovou 34 testes Vitest e 16 Playwright com mock, typecheck, lint e build. A homologação com API/banco local e integrações permanece distinta. Esta revisão editorial não executa novos testes de runtime.

## Backup e registro

Preservar histórico Git e originais documentais com hashes, banco, Auth, Storage e infraestrutura como artefatos distintos. Backup completo exige teste de restauração em ambiente autorizado; não declarar por mera existência. Registrar data, SHA, resultado, risco, rollback e IDs na gestão oficial. [Governança Git](github-governance.md) e [roadmap](consolidacao/ROADMAP.md).
