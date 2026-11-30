# Contributing to RECOMPILE

Thanks for helping. This is the short version.

- **Bugs and ideas:** open an [issue](https://github.com/EttoreCSenatore/recompile/issues) with
  what you did, what you expected and what happened (the `?seed=` in the URL helps reproduce a run).
  Security problems go to [SECURITY.md](SECURITY.md) instead.
- **Code:** fork, create a branch, and open a pull request against `main`. `main` only takes pull
  requests, squash-merged once CI passes. Before pushing, run the same checks as CI:

  ```bash
  cd game
  npm ci
  npm run typecheck && npm run lint && npm test
  npm run build && npm run e2e
  ```

- **Game rules live in `game/src/sim/`** and never import the renderer; a rule change comes with a
  unit test in `game/tests/`.
- **Two languages:** the documentation site (`website/`) is in English and Brazilian Portuguese.
  A change to a docs page changes both (`website/docs/` and
  `website/i18n/pt-BR/docusaurus-plugin-content-docs/current/`). Check with `npm run build` in `website/`.
- **Assets:** only assets you made or ones under CC0 (or another licence compatible with Apache 2.0
  that allows redistribution). Add every third-party asset to [CREDITS.md](CREDITS.md).
- **Licence:** by contributing, you agree that your contribution is licensed under the
  [Apache License 2.0](LICENSE).

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
