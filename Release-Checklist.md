# Release Checklist

Dittobot releases should be boring, tagged, and validated.

## 1. Update Release Notes

Update `CHANGELOG.md` and any relevant README/wiki links.

## 2. Run Local Validation

```bash
PLUGIN_VERSION=X.Y.Z
python3 scripts/build_release_assets.py --version "$PLUGIN_VERSION"
python3 scripts/check_release_assets.py "dist/release-v$PLUGIN_VERSION" --version "$PLUGIN_VERSION"
python3 scripts/check_marketplace.py --version "$PLUGIN_VERSION"
python3 -m py_compile scripts/*.py
tmpdir="$(mktemp -d)"
mkdir -p "$tmpdir/codex-skills"
ln -s "$(pwd)" "$tmpdir/codex-skills/dittobot"
python3 scripts/check_install.py --install-dir "$tmpdir/codex-skills/dittobot"
python3 scripts/install.py --install-dir "$tmpdir/codex-skills/dittobot-installed"
python3 scripts/install.py --copy --install-dir "$tmpdir/codex-skills/dittobot-installed-copy"
python3 scripts/check_install.py --install-dir "$tmpdir/codex-skills/dittobot-installed-copy"
bash -n install.sh
archive="$tmpdir/dittobot.tar.gz"
tar -czf "$archive" --exclude .git --exclude dist -C "$(dirname "$PWD")" "$(basename "$PWD")"
DITTOBOT_ARCHIVE_URL="file://$archive" bash install.sh --install-dir "$tmpdir/codex-skills/dittobot-one-line"
python3 scripts/check_install.py --install-dir "$tmpdir/codex-skills/dittobot-one-line"
```

The release builder runs skill validation, the 100-case regression suite, plugin package checks, skill/plugin ZIP checks, scorecard generation, checksum writing, and exact asset verification.

## 3. Inspect Live-Eval Prompts Without API Calls

```bash
python3 scripts/live_eval.py --list-cases --prompt-mode source_only
python3 scripts/live_eval.py --print-prompts --prompt-mode source_only --limit 2
```

## 4. Optionally Run A Bounded Live Smoke Test

```bash
python3 scripts/live_eval.py --prompt-mode source_only --limit 5
python3 scripts/live_eval.py --limit 10 --save-jsonl live-eval-results.local.jsonl
python3 scripts/live_report.py live-eval-results.local.jsonl --fail-under 0.95
python3 scripts/scorecard.py --transcript live-eval-results.local.jsonl --plugin-dir dist/dittobot-plugin --version "$PLUGIN_VERSION" --fail-under-score 0.95
```

For exploratory transcript rollups where failures should still produce a report, use `--fail-under-score 0` and do not describe the result as a passing quality score.

## 5. Commit And Push

```bash
git status --short
git add .
git commit -m "..."
git push
```

Wait for GitHub Actions to pass.

## 6. Run Plugin Validator When Available

```bash
PLUGIN_VERSION=X.Y.Z
python3 scripts/build_plugin.py --version "$PLUGIN_VERSION" --validator path/to/validate_plugin.py --require-validator
```

## 7. Tag The Release

Confirm GitHub's skill publisher is warning-free and the release-tag ruleset is active:

```bash
gh skill publish --dry-run skills
gh api repos/RegionallyFamous/dittobot/rulesets --jq '.[] | select(.target == "tag") | .name'
```

```bash
PLUGIN_VERSION=X.Y.Z
git tag -a "v$PLUGIN_VERSION" -m "Dittobot v$PLUGIN_VERSION"
git push origin "v$PLUGIN_VERSION"
```

## 8. Create The GitHub Release

Create the release as a draft, upload assets, then publish it. This lets GitHub lock the published release when immutable releases are enabled.

```bash
PLUGIN_VERSION=X.Y.Z
gh release create "v$PLUGIN_VERSION" \
  "dist/release-v$PLUGIN_VERSION/dittobot-skill-v$PLUGIN_VERSION.zip" \
  "dist/release-v$PLUGIN_VERSION/dittobot-plugin-v$PLUGIN_VERSION.zip" \
  "dist/release-v$PLUGIN_VERSION/dittobot-scorecard-v$PLUGIN_VERSION.json" \
  "dist/release-v$PLUGIN_VERSION/SHA256SUMS" \
  --verify-tag \
  --fail-on-no-commits \
  --title "Dittobot v$PLUGIN_VERSION" \
  --generate-notes \
  --draft

gh release edit "v$PLUGIN_VERSION" --draft=false
gh release view "v$PLUGIN_VERSION" --json isImmutable
```

Mention live smoke tests separately from deterministic release proof.

`main` may be ahead of the latest tagged release. Use releases when you want a stable install point; use `main` when you want the newest improvements.
