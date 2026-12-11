# Arquitetura técnica

Baseline de inspeção: `a875ee36a73fb8684baf50d656157d06d9c5bd42`, código da main recuperada `43d6bf3`. Leitura estática histórica; a base técnica auditada em 10–11/12 é `96b01fe`. Consultar o [estado vigente](consolidacao/GUIA_CANONICO.md) para evidências posteriores; não inferir paridade de deployments.

## Stack e organização

- React 19, React Router 7, TypeScript 5.7, Vite 8, Tailwind CSS v4, Supabase JS 2; versões efetivas dependem do lockfile. pnpm 10.34.3 declarado em [package.json](../package.json).
- [Entrada React](../src/main.tsx) seleciona App ou experiência de Boas-vindas. [App](../src/App.tsx) monta AppProvider, OfflineSyncManager, BrowserRouter e PwaUpdateBanner.
- AppContext concentra estado e autenticação; [API principal](../src/lib/api.ts) mapeia registros, leitura e escrita; módulos em src/lib separam importação, mailing, configurações, métricas, integração e sincronização offline.
- [Cliente Supabase](../src/lib/supabase.ts), migrations e funções em supabase/. Nunca usar credenciais privilegiadas no frontend. Consulte [banco](BANCO_DE_DADOS.md).
- Vercel usa rewrite SPA. Produção legada e preview recuperado são ambientes distintos, descritos no [guia de desenvolvimento](GUIA_DESENVOLVIMENTO.md).

## Rotas principais observadas em App.tsx

| Caminho | Módulo |
|---|---|
| /login | Login institucional |
| / | Dashboard |
| /eventos, /eventos/novo, /eventos/:id, /eventos/:id/editar | Eventos |
| /mailing | Mailing |
| /contatos, /contatos/novo, /contatos/importar, /contatos/:id | Contatos |
| /organizacoes, /organizacoes/nova, /organizacoes/importar, /organizacoes/:id | Organizações |
| /segmentacoes, /relatorios | Segmentações e relatórios |
| /configuracoes, /configuracoes/:section | Configurações (redirect para perfil) |

O App mantém a interface visível durante revalidação de sessão se já houver usuário; sem usuário redireciona para login. Não confundir guard de UI com RLS/autorização efetiva.

## Guia de Boas-vindas

[WelcomeGuideRoot](../src/welcome/WelcomeGuideRoot.tsx) seleciona a experiência pelo hostname bemvindo.eventosinvestrs.com.br ou caminho /bemvindo; admin em /admin nesse subdomínio ou /bemvindo/admin na aplicação. Não é segundo projeto independente. A entrada registra service worker apenas na plataforma principal; consulte [Guia e administração](GUIA_BOAS_VINDAS_E_ADMIN.md) e [Eventos e check-in](EVENTOS_E_CHECKIN.md) para limites offline.

## Testabilidade

Scripts declarados: typecheck, lint, test (Vitest), build (Vite), test:e2e e test:e2e:critical. Playwright utiliza interceptação sintética; não comprova segurança do banco real. [Guia de QA](GUIA_DESENVOLVIMENTO.md).
