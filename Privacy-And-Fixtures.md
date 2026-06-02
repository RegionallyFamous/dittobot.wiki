# Privacy And Fixtures

Voice samples are personal. Bad rewrites can contain customer data, secrets, legal detail, health information, HR material, or internal company facts. Treat them as sensitive.

## Public Rule

Do not publish another person's samples unless you have explicit permission and have redacted sensitive details.

Keep local drafts and profiles in ignored files:

- `*.local.md`
- `*.local.json`
- `*.local.jsonl`

## Prefer File Inputs

Inline command arguments can land in shell history. For private drafts, prefer files.

```bash
python3 scripts/failure_fixture.py \
  --case-id thought_dump_example_99 \
  --source-file source.local.md \
  --failed-rewrite-file failed.local.md \
  --desired-rewrite-file desired.local.md \
  --redact-term "PrivateCo=[COMPANY_1]" \
  --preserve-uncertainty
```

`failure_fixture.py` redacts obvious secrets/contact data, applies explicit replacements, audits the failed rewrite, audits the desired rewrite, and emits a public-safe `Case(...)` candidate.

## Redact An Issue Report

Use `redact_case.py` when you only need a redacted bug report.

```bash
python3 scripts/redact_case.py \
  --case-id thought_dump_example_99 \
  --source-file source.local.md \
  --rewrite "bad but redacted output" \
  --expected "desired passing rewrite" \
  --voice "dry little joke" \
  --replace "PrivateCo=[COMPANY_1]"
```

## What To Redact

- API keys, access tokens, passwords, cookies, and credentials.
- Customer names and identifying details.
- Private drafts.
- Legal, medical, HR, or financial facts.
- Internal roadmaps, incidents, metrics, or commitments.
- Any quote the original writer would not want public.

## Transcript Privacy

Saved live-eval transcripts must use `.local.jsonl`. They store hashes by default. Only use `--save-raw-source` or `--save-raw-output` when the text is safe to keep locally.
