# Install

## Requirements

- Codex with skills support.
- Python 3 for installer and validation scripts.
- A macOS/Linux shell for symlink installs. Windows users can use copy installs.

## Clone

```bash
git clone https://github.com/RegionallyFamous/dittobot.git
cd dittobot
```

## Install Into Codex

The installer backs up an existing `~/.codex/skills/dittobot`, creates a symlink by default, and runs the install verifier.

```bash
python3 scripts/install.py
```

Use `--copy` if you cannot or do not want to symlink. Copy installs include only the installable skill package files.

```bash
python3 scripts/install.py --copy
```

Symlinks are preferred because they prevent drift. If you use a copy install, rerun the installer after updates so stale package files are replaced cleanly.

## Manual Symlink Install

```bash
mkdir -p ~/.codex/skills
if [ -e ~/.codex/skills/dittobot ]; then
  mv ~/.codex/skills/dittobot ~/.codex/skills/dittobot.backup.$(date +%s)
fi
ln -s "$(pwd)" ~/.codex/skills/dittobot
```

## Verify Install

```bash
python3 scripts/check_install.py
```

Expected result for a symlink install:

```text
Installed skill matches repo (symlink): ...
```

Expected result for a copy install:

```text
Installed skill matches repo (copy): ...
```

## What Gets Installed

The installable package includes:

- `SKILL.md`
- `agents/openai.yaml`
- icon assets
- optional references
- helper scripts for validation, audits, rewrite reports, regression-case scaffolding, voice probing, live reporting, scorecards, and optional live eval

Normal Dittobot use does not run or load the scripts or references.

## Build A Local Plugin Package

```bash
python3 scripts/build_plugin.py
python3 scripts/check_plugin_package.py dist/dittobot-plugin --version 0.2.0
```

The generated package lives in `dist/dittobot-plugin` and is ignored by git. It contains `.codex-plugin/plugin.json`, Codex UI metadata, original Dittobot icon assets, and the installable skill under `skills/dittobot/`.

