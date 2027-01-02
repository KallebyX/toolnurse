# Contribuindo

## Antes de começar

Leia o `README.md` deste repo (o que é, stack, como rodar) e, se existir,
`AGENTS.md` e `docs/`. Não invente comando: use os scripts do manifesto
(`package.json`, `pyproject.toml`, etc.).

## Commits e PRs

- Conventional Commits: `tipo(escopo): descrição`
  (`feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, `chore`).
- Um PR = uma mudança revisável; título do PR segue o mesmo formato
  (é o commit de squash e o que o release-please lê).
- PR pronto só com prova: testes do escopo executados, CI verde e, quando
  há UI/mobile, conferência em aparelho real ou N/A justificado.
- Sem segredo, dado pessoal/de saúde/financeiro em código, commit ou anexo.

## Versões

Versão é do release-please (config + manifest no repo): não edite versão
na mão. Ver `docs/VERSOES-E-RELEASE.md` quando existir.

## Segurança

Vulnerabilidade não vai para issue pública: ver `SECURITY.md`.
