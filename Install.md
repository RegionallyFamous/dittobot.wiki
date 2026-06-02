# Install

## Requirements

- Codex with skills support.
- Python 3 for installer and validation scripts.
- A macOS/Linux shell for the terminal installer and symlink installs. Windows users can use copy installs from a downloaded repo.

## Recommended Install From Codex

This is the normal path for people who do not want to learn git before fixing a sentence. Open Codex and paste:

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
curl -fsSL https://raw.githubusercontent.com/RegionallyFamous/dittobot/main/install.sh | bash
```

The script downloads the current GitHub archive, installs a copy into the Codex user skills folder, backs up an existing Dittobot install if needed, and runs the install verifier. It does not use `sudo`.

If you want to inspect the script first:

```bash
curl -fsSLO https://raw.githubusercontent.com/RegionallyFamous/dittobot/main/install.sh
less install.sh
bash install.sh
```

To install somewhere custom:

```bash
curl -fsSL https://raw.githubusercontent.com/RegionallyFamous/dittobot/main/install.sh | bash -s -- --install-dir "$HOME/.agents/skills/dittobot"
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

## Build A Local Plugin Package

```bash
python3 scripts/build_plugin.py
python3 scripts/check_plugin_package.py dist/dittobot-plugin --version 0.2.0
```

The generated package lives in `dist/dittobot-plugin` and is ignored by git. It contains `.codex-plugin/plugin.json`, Codex UI metadata, original Dittobot icon assets, and the installable skill under `skills/dittobot/`.

## Discovery Options

The best install path is not always the best discovery path.

- **`$skill-installer` from Codex** is the best immediate public path for non-developers. It lets the user ask Codex to install the GitHub repo instead of sending them into Terminal.
- **GitHub plus terminal installer** is the best fallback. It is controlled by this repo, does not use `sudo`, and can be inspected before running.
- **Codex plugin packaging** is the right direction for reusable Codex distribution. Dittobot already has a plugin package builder, so a future release can ship a tested plugin bundle or marketplace entry without changing the skill itself.
- **agentskill.sh-style directories** are worth submitting to because they can import `SKILL.md` files from GitHub, show security signals, and sync from the repo. Treat them as discovery, not the source of truth.
- **skills.sh-style directories** are also worth supporting. They make skills searchable and can install from GitHub with an `npx` command, but third-party directories cannot guarantee every listed skill is good or safe.

Recommended order:

1. Lead with `$skill-installer` in Codex.
2. Keep the GitHub repo and terminal installer as the fallback.
3. Submit the repo to agentskill.sh so people can find it by name and category.
4. Let skills.sh index/install it from GitHub once people use `npx skills add RegionallyFamous/dittobot`.
5. Publish a Codex plugin package or marketplace entry when the plugin install flow is smoother for non-developers than the current skill install flow.
