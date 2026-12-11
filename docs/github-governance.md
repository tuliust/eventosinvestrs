# Governança do GitHub

**Atualização de 11/12/2026:** a frente documental precede a execução técnica ordinária. Não acionar CI ou deploy apenas para reorganizar Markdown. Os requisitos de proteção descritos abaixo são recomendações/fluxo técnico, não prova de ruleset configurado. Usar revisão de diff, validações documentais, branch candidata e registro de evidências. Para integração técnica, verificar gates vigentes e gatilhos; não dispensar testes nem contornar proteção. A criação de PR aciona o workflow existente; não abrir PR documental até autorização para CI. Uma branch candidata não é integração. Conferir vínculos e regras de deployment antes de criar a branch. Não publicar evidências privadas em branches, commits, issues ou PRs públicos.

## Fluxo obrigatório

A branch `main` representa o código integrado e não deve receber desenvolvimento direto.

Toda alteração deve seguir este fluxo:

1. conferir árvore, branch e SHA; atualizar refs com `git fetch origin --no-prune --no-prune-tags`, sem descartar trabalho local;
2. criar uma branch a partir da `main`;
3. implementar e validar a alteração;
4. abrir Pull Request para `main`;
5. aguardar o CI concluir com sucesso;
6. revisar o diff;
7. fazer merge somente após as verificações obrigatórias.

## Convenção de branches

Use os prefixos abaixo para novas branches técnicas; preserve as branches documentais existentes e a convenção docs/ quando adotada pelo programa:

- `feature/<descricao>` — novas funcionalidades;
- `fix/<descricao>` — correções;
- `chore/<descricao>` — infraestrutura, dependências, CI e manutenção;
- `docs/<descricao>` — revisão exclusivamente documental.

Exemplos:

- `feature/importacao-luma`;
- `fix/checkin-duplicado`;
- `chore/atualizar-dependencias`.

Branches antigas com o prefixo `feat/` podem permanecer no histórico, mas novas implementações devem usar `feature/`.

## Proteção recomendada para `main`

A integração utilizada pelo ChatGPT não expõe ações administrativas de branch protection/rulesets. Portanto, esta configuração deve ser feita manualmente por um administrador do repositório.

No GitHub, acesse **Settings → Rules → Rulesets → New ruleset → New branch ruleset** e configure:

- **Ruleset name:** `Protect main`;
- **Enforcement status:** `Active`;
- **Target branches:** incluir somente `main`;
- **Restrict deletions:** habilitado;
- **Block force pushes:** habilitado;
- **Require a pull request before merging:** habilitado;
- **Required approvals:** pelo menos 1 quando houver outro revisor disponível; se o projeto estiver temporariamente com um único mantenedor, o requisito de PR pode ser mantido com 0 aprovações até existir segundo revisor;
- **Dismiss stale pull request approvals when new commits are pushed:** recomendado;
- **Require conversation resolution before merging:** recomendado;
- **Require status checks to pass:** habilitado;
- selecionar como checks obrigatórios, depois que o workflow tiver executado ao menos uma vez:
  - `CI / quality`;
  - `CI / e2e`;
- **Require branches to be up to date before merging:** habilitado;
- não criar bypass permanente para desenvolvimento cotidiano; se um bypass administrativo for necessário para incidente operacional, deve ser excepcional e documentado.

## CI técnico versionado — não acionar para documentação

O workflow `.github/workflows/ci.yml` executa em `pull_request` e em `push` para `main`:

- instalação das dependências;
- `pnpm typecheck`;
- `pnpm lint`;
- `pnpm test`;
- `pnpm build`;
- suíte E2E Playwright em job separado.

Qualquer etapa com erro encerra o job com falha. O workflow não contém credenciais reais da Invest RS ou do Supabase.

## Segredos e dados

Nunca versionar:

- `.env.local` ou outros arquivos `.env` reais;
- `service_role` do Supabase;
- senhas de banco;
- API keys do Beehiiv ou de qualquer integração;
- arquivos de mailing, CSV Luma ou fixtures contendo dados pessoais reais.

Testes automatizados devem usar somente dados sintéticos.

## Merge

Preferir **Squash and merge** para branches de implementação, mantendo um commit lógico por PR na `main`. O PR deve indicar claramente:

- escopo;
- testes executados;
- alterações de banco, se houver;
- riscos conhecidos ou itens não cobertos.
