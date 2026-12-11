# Invest RS — Plataforma de Eventos

Aplicação institucional React/TypeScript para gestão de eventos, contatos, organizações, inscrições, mailing e check-in. A experiência pública de Boas-vindas compartilha a mesma codebase.

## Comece aqui

- [Índice canônico e instruções permanentes](docs/README.md): documentação por assunto.
- [Guia de continuidade](docs/consolidacao/GUIA_CANONICO.md): estado vigente, ambientes e limites.
- [Desenvolvimento e QA](docs/GUIA_DESENVOLVIMENTO.md): configuração local e testes.
- [Contrato operacional](docs/consolidacao/CONTRATO_OPERACIONAL.md) e [roadmap](docs/consolidacao/ROADMAP.md): critérios e próximas etapas.
- [Histórico](docs/historico/README.md): recuperação e registros anteriores.

## Desenvolvimento

Use Node compatível com o lockfile e pnpm 10.34.3. Configure somente um backend autorizado e isolado; o arquivo [`.env.example`](.env.example) serve de referência. Nunca copie credenciais de produção para testes ou exponha chaves privilegiadas em variáveis VITE_*.

```bash
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm test
pnpm build
```

Os testes E2E de navegador usam um backend sintético interceptado pelo Playwright. O guia de QA descreve preparação e execução. Um servidor de desenvolvimento comum não herda automaticamente essa interceptação.

Não executar bootstrap, seed, push de migrations ou importação no banco recuperado. Não abrir PR, disparar CI ou publicar apenas para reorganizar documentação; conferir gatilhos e autorização conforme a [governança Git](docs/github-governance.md).

## Operação

A recuperação local foi encerrada em 24/11/2026. A situação da publicação legada, do Preview 2027 e da homologação atual está exclusivamente no [guia de continuidade](docs/consolidacao/GUIA_CANONICO.md). O banco original e o Guia de Boas-vindas devem ser preservados. Novos usuários exigem autorização administrativa; a autoinscrição não é um requisito do produto. A [segurança](docs/SEGURANCA_E_PRIVACIDADE.md) define os limites de acesso.

Documentos históricos não são comandos de retomada. Evidências privadas e dados pessoais não devem ser publicados neste repositório.
