# Contributing

This repository is generated and maintained by automation. **Commits are restricted to the
`norbe-ci` account.** Two independent layers enforce that:

## 1. Server-side (GitHub ruleset)

A branch ruleset on `main` restricts who may push to the **`norbe-ci`** account only. A push
from any other actor is rejected by GitHub before it lands — no local setup required.

## 2. Local hook (defence in depth)

[`.githooks/pre-commit`](./.githooks/pre-commit) rejects any commit whose git identity is not
`norbe-ci`, and blocks staged secrets (API keys, tokens, private keys) from ever entering this
public repo. Enable it once per clone:

```sh
git config core.hooksPath .githooks
```

The required commit identity is:

```sh
git config user.name  "norbe-ci"
git config user.email "305697248+norbe-ci@users.noreply.github.com"
```

## Source of truth

The kit is generated inside the private **Norbelys monorepo** and mirrored here — this repo is
added there as a **git submodule**. Make changes in the monorepo, then the automation publishes
them here. Do not edit files here directly.
