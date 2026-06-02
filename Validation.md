# Validation

Dittobot's main quality check is deterministic and model-free. The release suite should pass before publishing changes.

## Core Checks

```bash
python3 scripts/validate_skill.py
python3 scripts/public_copy_check.py --description "Paste messy notes. Get sharp rewrites that sound like you on a good day."
python3 scripts/regression_100.py
python3 -m py_compile scripts/*.py
```

Expected results include:

```text
Skill repo validation passed.
Public copy check passed.
VALIDATOR SELF-TESTS: PASS
TOTAL: 100/100 passed
```

`public_copy_check.py` is repo-only release hygiene. It protects the README and repo description from stiff marketing mush, missing in-process examples, and awkward public phrases such as "committee paste." It is intentionally not part of the installed skill package.

## Lab Tool Smoke Checks

```bash
python3 scripts/audit.py --source "I think notice may be due in 10 days." --rewrite "I think notice may be due in 10 days." --preserve-uncertainty --protected "10 days"
python3 scripts/rewrite_report.py --source "I think notice may be due in 10 days." --rewrite "I think notice may be due in 10 days." --protected "10 days" --preserve-uncertainty
python3 scripts/case_lab.py --case-id sample_case_01 --source "rough but redacted source" --rewrite "clean but still redacted rewrite" --must "redacted"
python3 scripts/voice_probe.py --sample "This draft is not bad. It just apologizes for existing."
```

## Voice Profile Contract Check

```bash
profile="$(mktemp)"
python3 scripts/voice_profile.py compile \
  --sample "This draft is not bad. It just walks into the room and apologizes for existing. I want the useful bit without the meeting oatmeal." \
  --out "$profile"
python3 scripts/voice_profile.py validate "$profile"
```

## Privacy Fixture Checks

```bash
python3 scripts/redact_case.py \
  --case-id redacted_case_01 \
  --source "Person A has nick@example.com and sk-abc123456789012345678." \
  --rewrite "Person A shipped it." \
  --expected "Person A still needs the note fixed." \
  --json

python3 scripts/failure_fixture.py \
  --case-id fixture_case_01 \
  --source "[[keep: 10 days]] [[voice: haunted changelog]] I think notice may be due in 10 days." \
  --failed-rewrite "Notice is due in 10 days." \
  --desired-rewrite "I think notice may be due in 10 days, haunted changelog and all." \
  --preserve-uncertainty \
  --allow-inline-private \
  --json
```

## Package And Install Checks

```bash
PLUGIN_VERSION=0.2.0
python3 scripts/build_plugin.py --version "$PLUGIN_VERSION" --validator ""
python3 scripts/check_plugin_package.py dist/dittobot-plugin --version "$PLUGIN_VERSION"
python3 scripts/scorecard.py --plugin-dir dist/dittobot-plugin --version "$PLUGIN_VERSION"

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

## What The Suite Covers

The 100 primary fixtures cover corporate slop, blunt Slack, legal precision, apologies, concision, odd voice, technical notes, unsupported claims, sensitive writing, messy thought dumps, reusable profile boundaries, format preservation, diagnosis-only requests, exact word counts, and no-dash constraints.
