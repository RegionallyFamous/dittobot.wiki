# Install

## Requirements

- Codex with skills support.
- Python 3 for installer and validation scripts.
- A macOS/Linux shell for the terminal installer and symlink installs. Windows users can use copy installs from a downloaded repo.

## Recommended Install From Codex

This is the normal path. Open Codex and paste:

```text
Use $skill-installer to install Dittobot from GitHub repo RegionallyFamous/dittobot. Use path "." and install it as "dittobot".
```

Then start a new Codex session and use:

```text
Use $dittobot on this:

[paste draft]
```

The built-in installer handles the GitHub download and places the skill in the active Codex skills folder for that environment.

## Terminal Fallback

Use this if you prefer Terminal or if `$skill-installer` is not available:

```bash
curl -fsSL https://raw.githubusercontent.com/RegionallyFamous/dittobot/v0.2.2/install.sh | DITTOBOT_REF=v0.2.2 bash
```

The script downloads the tagged GitHub archive, installs a copy into the Codex user skills folder, backs up an existing Dittobot install if needed, and runs the install verifier. It does not use `sudo`.

To install from `main` instead of the release tag:

```bash
curl -fsSL https://raw.githubusercontent.com/RegionallyFamous/dittobot/main/install.sh | DITTOBOT_REF=main bash
```

If you want to inspect the script first:

```bash
curl -fsSLO https://raw.githubusercontent.com/RegionallyFamous/dittobot/v0.2.2/install.sh
less install.sh
DITTOBOT_REF=v0.2.2 bash install.sh
```

To install somewhere custom:

```bash
curl -fsSL https://raw.githubusercontent.com/RegionallyFamous/dittobot/v0.2.2/install.sh | DITTOBOT_REF=v0.2.2 bash -s -- --install-dir "$HOME/.agents/skills/dittobot"
```

## Clone

Use this path if you want to edit Dittobot, run the full test suite, or keep a live symlinked checkout.

```bash
git clone https://github.com/RegionallyFamous/dittobot.git
cd dittobot
```

## Install Into Codex

Codex's current documented user skill folder is `~/.agents/skills`. The installer backs up an existing `~/.agents/skills/dittobot`, creates a symlink by default, and runs the install verifier.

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
mkdir -p ~/.agents/skills
if [ -e ~/.agents/skills/dittobot ]; then
  mv ~/.agents/skills/dittobot ~/.agents/skills/dittobot.backup.$(date +%s)
fi
ln -s "$(pwd)" ~/.agents/skills/dittobot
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

The `$skill-installer` path installs the GitHub repo root as the skill folder. That is intentionally simple: it gives Codex the `SKILL.md`, metadata, references, scripts, README, and repo docs in one download.

The terminal installer's copy mode installs a smaller package:

- `SKILL.md`
- `agents/openai.yaml`
- icon assets
- optional references
- helper scripts for validation, audits, rewrite reports, regression-case scaffolding, voice probing, live reporting, scorecards, and optional live eval

Normal Dittobot use does not run or load the scripts or references.

## GitHub CLI Install

GitHub CLI's skill commands are useful when you want an explicit release pin:

```bash
gh skill install RegionallyFamous/dittobot skills/dittobot --agent codex --scope user --pin v0.2.2
```

To install the newest repo state instead of a tagged release, omit the version:

```bash
gh skill install RegionallyFamous/dittobot skills/dittobot --agent codex --scope user
```

Pinned installs intentionally stay pinned. To check for updates:

```bash
gh skill update dittobot --dry-run
```

Use `gh skill update --unpin dittobot` only when you want the install to move to the latest available version.

## Codex Plugin Marketplace Source

Dittobot also ships repo plugin marketplace metadata. To add it as a plugin source in Codex:

```bash
codex plugin marketplace add RegionallyFamous/dittobot --ref v0.2.2
```

Then open the Codex plugin directory, choose the Dittobot marketplace source, and install the plugin. The bundled skill becomes available after plugin install.

## Uploadable Skill ZIP

Download `dittobot-skill-v0.2.2.zip` from the [v0.2.2 release](https://github.com/RegionallyFamous/dittobot/releases/tag/v0.2.2). Use this for skill surfaces that support local ZIP uploads.

Verify the asset:

```bash
gh release download v0.2.2 --repo RegionallyFamous/dittobot --pattern 'dittobot-skill-v0.2.2.zip' --pattern 'SHA256SUMS'
grep 'dittobot-skill-v0.2.2.zip' SHA256SUMS | shasum -a 256 -c -
```

## Build Local Release Packages

```bash
python3 scripts/build_release_assets.py --version 0.2.2
python3 scripts/check_release_assets.py dist/release-v0.2.2 --version 0.2.2
```

The release directory contains the skill ZIP, plugin ZIP, public scorecard JSON, and `SHA256SUMS`. The plugin package contains `.codex-plugin/plugin.json`, Codex UI metadata, icon assets, and the installable skill under `skills/dittobot/`.

Discovery directories, third-party listings, and marketplace notes live on [Distribution](Distribution).
