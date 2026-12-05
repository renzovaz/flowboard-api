# Como contribuir

O projeto segue o **GitHub Flow**: a branch `main` está sempre implantável e toda mudança entra por Pull Request.

## Branches

Formato `tipo/descricao-curta`, com os tipos `feature`, `fix`, `refactor`, `test`, `ci`, `docs`, `chore` e `demo` (demonstrações que **não** são mescladas).

Exemplo: `feature/story-board-moves`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/pt-br/), com tipo e escopo em inglês e descrição em português, no imperativo:

```
feat(stories): adiciona movimentação no quadro com limite de WIP
fix(domain): restaura comparação inclusiva no limite de WIP
```

Cada commit representa uma mudança lógica que compila e passa nos testes.

## Pull Requests

1. Abra o PR para a `main` usando o template (regras afetadas, como testar e checklist).
2. Os checks obrigatórios do CI precisam passar e o PR precisa de 1 aprovação (veja [Revisão](#revisão)). O ruleset bloqueia o merge caso contrário.
3. O merge usa **merge commit**, preservando os commits individuais no histórico.
4. Referencie a issue com `Closes #N`.

## Dependências

Ao alterar `Directory.Packages.props`, rode `dotnet restore` localmente e commite os `packages.lock.json` atualizados **no mesmo commit**. O CI usa `--locked-mode` e falha se os arquivos estiverem desatualizados.

## Migrations

Somente alterações **aditivas** (ADR-008). Remoções e renomeações seguem *Expand/Contract* em releases separadas.

## Checks obrigatórios

Os nomes dos jobs do CI (`build-test`, `secret-scan`, `docker-build`) são referenciados pelo ruleset da `main`. Renomear um job exige atualizar o ruleset.

## Colaboradores

Desde 05/12/2026 o projeto tem três integrantes com permissão de escrita (`@renzovaz`, `@kelvinrsss` e `@KaioKaoz`), todos listados no `CODEOWNERS`. Até essa data o desenvolvimento foi individual.

## Revisão

- Todo PR para a `main` precisa de **1 aprovação** de outra pessoa (ADR-028). O GitHub não permite aprovar o próprio PR.
- Os code owners são solicitados automaticamente como revisores. Qualquer um deles pode aprovar.
- Comentários de revisão precisam estar **resolvidos** antes do merge.
- Um novo commit no PR **descarta** a aprovação anterior. Isso inclui atualizar a branch com a `main` (exigido pelo ruleset): nesse caso, peça uma nova aprovação.
- PRs do Dependabot também passam por revisão humana.
