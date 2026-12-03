---
name: ui-ux-pro-max-cli-setup
description: Diagnose and install UI/UX Pro Max for GitHub Copilot, especially when global npm commands conflict on Windows.
---

# UI/UX Pro Max CLI Setup

Use this skill when installing or troubleshooting the `ui-ux-pro-max-cli` package for GitHub Copilot on Windows.

## Diagnose the executable before reinstalling

The npm package `ui-ux-pro-max-cli` and the separate package `uipro-cli` can both provide a global executable named `uipro`. A command collision can make npm fail with `EEXIST` while the shell continues to run the older CLI, which may not recognize current options such as `--global`.

In Git Bash, inspect the command and installed package versions:

```bash
type -a uipro
npm ls -g --depth=0
uipro --version
uipro init --help
```

For example, if `npm ls -g` lists `uipro-cli@2.2.3` and `uipro --version` returns `2.2.3`, the current command is the older package, not the intended UI/UX Pro Max CLI.

## Resolve a confirmed collision

If `uipro-cli` is not needed, remove both packages before installing the current CLI:

```bash
npm uninstall -g uipro-cli ui-ux-pro-max-cli
npm install -g ui-ux-pro-max-cli@latest
hash -r
type -a uipro
uipro --version
```

Do not uninstall `uipro-cli` if other workflows depend on it. Do not use npm `--force` or delete a colliding shim until confirming which package owns it. Windows `EPERM` cleanup warnings can indicate locked files; close shells or processes using the CLI and retry after resolving the executable collision.

## Install for Copilot and verify the scope

With the current CLI installed, run:

```bash
uipro init --ai copilot --global
```

The installer output is authoritative about the integration target. In the verified version 2.15.0, it reported GitHub Copilot global installation under `.github/prompts/`. This creates prompt files, not necessarily a `SKILL.md` skill entry, so the Copilot skill catalog may not increase. Restart the coding assistant after successful installation.

This repository is PHP and has no `package.json`; running `npm install` in its root is unrelated and will fail with `ENOENT`. The global CLI installation does not require adding Node dependencies to the PHP application.
