# Release Checklist

Dittobot releases should be boring, tagged, and validated.

## 1. Update Release Notes

Update `CHANGELOG.md` and any relevant README/wiki links.

## 2. Run Local Validation

```bash
PLUGIN_VERSION=0.2.0
python3 scripts/validate_skill.py
python3 scripts/public_copy_check.py --description "Paste messy notes. Get sharp rewrites that sound like you on a good day."
python3 scripts/regression_100.py
python3 scripts/audit.py --source "I think notice may be due in 10 days." --rewrite "I think notice may be due in 10 days." --preserve-uncertainty --protected "10 days"
python3 scripts/rewrite_report.py --source "I think notice may be due in 10 days." --rewrite "I think notice may be due in 10 days." --protected "10 days" --preserve-uncertainty
python3 scripts/case_lab.py --case-id sample_case_01 --source "rough but redacted source" --rewrite "clean but still redacted rewrite" --must "redacted"
python3 scripts/voice_probe.py --sample "This draft is not bad. It just apologizes for existing."
profile="$(mktemp)"
python3 scripts/voice_profile.py compile --sample "This draft is not bad. It just walks into the room and apologizes for existing. I want the useful bit without the meeting oatmeal." --out "$profile"
python3 scripts/voice_profile.py validate "$profile"
python3 scripts/redact_case.py --case-id redacted_case_01 --source "Person A has nick@example.com and sk-abc123456789012345678." --rewrite "Person A shipped it." --expected "Person A still needs the note fixed." --json
python3 scripts/failure_fixture.py --case-id fixture_case_01 --source "[[keep: 10 days]] [[voice: haunted changelog]] I think notice may be due in 10 days." --failed-rewrite "Notice is due in 10 days." --desired-rewrite "I think notice may be due in 10 days, haunted changelog and all." --preserve-uncertainty --allow-inline-private --json
python3 scripts/build_plugin.py --version "$PLUGIN_VERSION" --validator ""
python3 scripts/check_plugin_package.py dist/dittobot-plugin --version "$PLUGIN_VERSION"
python3 scripts/scorecard.py --plugin-dir dist/dittobot-plugin --version "$PLUGIN_VERSION"
python3 scripts/build_skill_zip.py --version "$PLUGIN_VERSION"
python3 scripts/check_skill_zip.py "dist/dittobot-skill-v$PLUGIN_VERSION.zip"
python3 scripts/build_plugin_zip.py dist/dittobot-plugin --version "$PLUGIN_VERSION"
python3 scripts/check_plugin_zip.py "dist/dittobot-plugin-v$PLUGIN_VERSION.zip" --version "$PLUGIN_VERSION"
python3 scripts/write_checksums.py "dist/dittobot-skill-v$PLUGIN_VERSION.zip" "dist/dittobot-plugin-v$PLUGIN_VERSION.zip"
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
PLUGIN_VERSION=0.2.0
python3 scripts/build_plugin.py --version "$PLUGIN_VERSION" --validator path/to/validate_plugin.py --require-validator
```

## 7. Tag The Release

Confirm GitHub's skill publisher is warning-free and the release-tag ruleset is active:

```bash
gh skill publish --dry-run skills
gh api repos/RegionallyFamous/dittobot/rulesets --jq '.[] | select(.target == "tag") | .name'
```

```bash
PLUGIN_VERSION=0.2.0
git tag -a "v$PLUGIN_VERSION" -m "Dittobot v$PLUGIN_VERSION"
git push origin "v$PLUGIN_VERSION"
```

## 8. Create The GitHub Release

Build the public scorecard asset:

```bash
PLUGIN_VERSION=0.2.0
python3 scripts/scorecard.py --plugin-dir dist/dittobot-plugin --version "$PLUGIN_VERSION" --format json > "dist/dittobot-scorecard-v$PLUGIN_VERSION.json"
python3 scripts/write_checksums.py "dist/dittobot-skill-v$PLUGIN_VERSION.zip" "dist/dittobot-plugin-v$PLUGIN_VERSION.zip" "dist/dittobot-scorecard-v$PLUGIN_VERSION.json"
```

Create the release:

```bash
PLUGIN_VERSION=0.2.0
gh release create "v$PLUGIN_VERSION" \
  "dist/dittobot-skill-v$PLUGIN_VERSION.zip" \
  "dist/dittobot-plugin-v$PLUGIN_VERSION.zip" \
  "dist/dittobot-scorecard-v$PLUGIN_VERSION.json" \
  dist/SHA256SUMS \
  --title "Dittobot v$PLUGIN_VERSION" \
  --notes-file release-notes.md
```

Mention live smoke tests separately from deterministic release proof.

`main` may be ahead of the latest tagged release. Use releases when you want a stable install point; use `main` when you want the newest improvements.
