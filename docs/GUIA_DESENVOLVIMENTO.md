# Desenvolvimento, retomada, QA e release

## Retomada

A recuperação funcional local está encerrada desde 24/11/2026: build e sete grupos de navegação/login/leitura foram confirmados pelo responsável no banco original. Não reabrir recuperação, recriar demonstração ou copiar credenciais. Consultar [histórico](historico/HISTORICO_DO_PROJETO.md) e [issue de homologação #2](https://github.com/tuliust/eventosinvestrs/issues/2).

Antes de operar, verificar diretório, SHA, branch, status e referências remotas. Não descartar trabalho local. Em ambiente autorizado e isolado, scripts declarados no package.json:

```powershell
git status --short --branch
git fetch origin
git rev-list --left-right --count main...origin/main
pnpm --version
node --version
```

Node 22 está no workflow versionado; pnpm 10.34.3 declarado. Conferir compatibilidade do executor antes de instalar dependências. Para teste em ambiente isolado, depois de verificar configuração e scripts:

```powershell
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm test
pnpm build
pnpm test:e2e
```

Playwright pode exigir instalação do Chromium; não instalar automaticamente durante revisão documental. E2E intercepta Supabase com fixtures; não confundir com homologação autenticada real. Não imprimir .env.local. VITE_SUPABASE_URL e VITE_SUPABASE_PUBLISHABLE_KEY são variáveis públicas de referência; não copiar configurações reais para laboratório. Não executar dev host em rede desnecessária.

## Release

Em 24/11 o projeto Vercel legado eventos estava ligado a investrs2026/eventos, SHA 8613028, não à main recuperada. Subdomínio bemvindo verificado e disponível por HTTP; domínio principal não homologado/associado no registro histórico. Não inferir estado vivo a partir dessa fotografia. O preview isolado previsto deve ter acesso protegido, backend sintético, nenhum domínio de produção e nenhuma variável real. Ver [critérios históricos](https://github.com/tuliust/eventosinvestrs/blob/6b40f07f7231965149780137a2a91e30a8110c05/docs/sql/preview-isolado.md).

Antes de merge/deploy: reconciliar candidatos concorrentes, diff, testes, rollback, domínio, projeto Vercel e SHA. O CI versionado é acionado por PR e push na main; a branch documental possui regra específica de não deployment, não estender à produção por inferência. Não acionar CI nem deploy apenas por organização documental. Não alterar ligação Git ou domínios, especialmente bemvindo, sem homologação e autorização.

## Matriz de testes

O [contrato operacional](consolidacao/CONTRATO_OPERACIONAL.md) é a referência de aceite. Testar login/negação por papel, eventos/inscrições, check-in/reversão/duplicidade/offline, contatos e organização, matching Luma, mailing/consentimento, configuração com releitura, CMS do guia, privacidade, acessibilidade e responsividade. Distinguir inspeção estática, teste sintético, build, QA funcional e homologação. Esta revisão não executou nenhum teste de runtime.

## Backup e registro

Preservar histórico Git e originais documentais com hashes, banco, Auth, Storage e infraestrutura como artefatos distintos. Backup completo exige teste de restauração em ambiente autorizado; não declarar por mera existência. Registrar data, SHA, resultado, risco, rollback e IDs na gestão oficial. [Governança Git](github-governance.md) e [roadmap](consolidacao/ROADMAP.md).
