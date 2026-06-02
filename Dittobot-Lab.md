# Dittobot Lab

Dittobot is intentionally small in normal use, but the repo ships a lab bench for people who want to prove the editor is behaving.

## Audit A Rewrite

Use `audit.py` to check a source/rewrite pair without calling a model.

```bash
python3 scripts/audit.py \
  --source "[[keep: 10 days]] [[claim: may be due]] I think notice may be due in 10 days." \
  --rewrite "Notice is due in 10 days." \
  --preserve-uncertainty
```

Failed audits include stable failure codes such as `lost_uncertainty`, `generic_ai_marker`, `lost_protected_fact`, and `unexpected_wrapper`, plus broader buckets such as `uncertainty_drift` or `fact_loss`.

## Generate A Rewrite Report

Use `rewrite_report.py` when you want to show what survived the edit and what got risky.

```bash
python3 scripts/rewrite_report.py \
  --source "[[keep: 10 days]] [[voice: haunted changelog]] I think notice may be due in 10 days." \
  --rewrite "Notice is due in 10 days." \
  --preserve-uncertainty
```

The report is deterministic and model-free. It shows word-count movement, protected-fact status, voice-marker status, added numeric claims, generic AI markers, invented-detail markers, and stable failure codes.

## Scaffold A Regression Case

Use `case_lab.py` for a small public-safe case skeleton.

```bash
python3 scripts/case_lab.py \
  --case-id thought_dump_example_99 \
  --source "rough but redacted source" \
  --rewrite "clean but still redacted rewrite" \
  --must "redacted"
```

The workflow is simple: find a failure, audit it, convert it into a case, then teach Dittobot once instead of repeating the same warning forever.

## Probe Voice Signals

```bash
python3 scripts/voice_probe.py samples/*.local.md
```

`voice_probe.py` extracts observable style signals from local samples. It does not call a model.

## Keep The Lab Out Of Normal Use

The lab exists for validation, debugging, and regression design. Normal Dittobot use should stay light: paste the draft, let the skill preserve voice and facts, and return the rewrite.

