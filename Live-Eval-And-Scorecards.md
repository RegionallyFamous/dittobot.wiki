# Live Eval And Scorecards

Youish has two proof surfaces:

- deterministic scorecards over the 100-case fixture suite;
- optional sampled live-model smoke tests.

Do not confuse them. The deterministic scorecard is reproducible release proof. Live eval is a bounded smoke test against one model/API configuration.

The deterministic scorecard proves rule-following, not literary taste. It checks the constraints Youish claims to protect: better structure, concision, facts, uncertainty, format, package integrity, and anti-generic behavior.

## Inspect Cases Without API Calls

```bash
python3 scripts/live_eval.py --list-cases --prompt-mode source_only
python3 scripts/live_eval.py --print-prompts --prompt-mode source_only --limit 2
```

## Run A Bounded Live Smoke Test

```bash
export OPENAI_API_KEY="sk-..."
python3 scripts/live_eval.py --limit 10
python3 scripts/live_eval.py --prompt-mode source_only --limit 5
python3 scripts/live_eval.py --case legal_precision_01 --model "$OPENAI_MODEL"
```

Use `--limit`, `--case`, `--prompt-mode source_only`, `--ensure-source-only`, `--fail-fast`, `--max-failures`, or `--max-total-tokens` to keep cost bounded and target the messy-default path.

If `OPENAI_API_KEY` is not set, live eval skips cleanly unless `--require-key` is passed.

## Save And Report A Transcript

```bash
python3 scripts/live_eval.py \
  --limit 20 \
  --model gpt-5-mini \
  --fail-fast \
  --show-output-on-fail \
  --max-total-tokens 50000 \
  --save-jsonl live-eval-results.local.jsonl

python3 scripts/live_report.py live-eval-results.local.jsonl --fail-under 0.95
python3 scripts/live_report.py live-eval-results.local.jsonl --json
```

Saved JSONL transcripts are local debugging artifacts and must use `.local.jsonl` so they stay ignored.

## Replay A Transcript

Replays do not call the API, but they require raw `output` records.

```bash
python3 scripts/live_eval.py --limit 5 --save-jsonl replayable.local.jsonl --save-raw-output
python3 scripts/live_eval.py --replay-jsonl replayable.local.jsonl
```

API-error records without output are preserved as failures.

## Deterministic Scorecard

```bash
python3 scripts/scorecard.py
```

For plugin package checks:

```bash
PLUGIN_VERSION=X.Y.Z
python3 scripts/build_plugin.py --version "$PLUGIN_VERSION" --validator ""
python3 scripts/scorecard.py --plugin-dir dist/youish-plugin --version "$PLUGIN_VERSION"
```

The deterministic scorecard should stay perfect before release.

## Live Transcript Scorecard

```bash
python3 scripts/scorecard.py \
  --transcript live-eval-results.local.jsonl \
  --plugin-dir dist/youish-plugin \
  --version "$PLUGIN_VERSION" \
  --fail-under-score 0.95
```

Use `--fail-under-score 0` only for exploratory rollups where a failing live transcript should still render a report. Do not cite that as a passing quality result.

## Public Mode

Use `--public` when generating shareable scorecards from transcripts. It fails if transcript records contain raw `source` or `output` fields.

```bash
python3 scripts/scorecard.py --transcript live-eval-results.local.jsonl --public --format json
```

Custom API URLs are blocked unless you pass `--allow-custom-api-url`. Do that only for endpoints you trust with your bearer token and sample text.
