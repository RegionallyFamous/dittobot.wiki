# Voice Profiles

Voice profiles transfer editing taste, not old facts.

A good profile helps Dittobot preserve the writer's usual choices: directness, humor, sentence shape, punctuation habits, things to avoid, and lines that should not be smoothed away. It must not leak old project facts into a new draft.

## Build A Profile

```bash
python3 scripts/voice_profile.py compile samples/*.local.md \
  --profile-id my-default \
  --out voice-profile.local.json \
  --card-out voice-profile.local.md

python3 scripts/voice_profile.py validate voice-profile.local.json --strict
python3 scripts/voice_profile.py render voice-profile.local.json --format prompt-md
```

Profile files should be local unless every sample is safe to publish. Use `*.local.json` or `*.local.md` so git ignores them.

## Profile Rules

- Current draft facts beat profile evidence.
- Current audience beats old writing samples.
- Explicit user instructions beat inferred taste.
- Boundaries beat profile habits.
- Evidence phrases are examples, not catchphrases to paste everywhere.

## Fact Fences

Use lightweight fences when a draft has material that must survive.

```text
[[keep: Acme, 10 business days, not counsel]]
[[claim: may need to send notice]]
[[voice: haunted changelog]]
[[avoid: Legal has approved, robust, seamless]]
[[boundary: casual Slack voice does not apply to the customer notice]]
```

Dittobot treats these as private ledger entries and removes the markup from the rewrite unless asked to preserve it.

## When Not To Use A Profile

Do not apply an old profile when it would make a precise, sensitive, or audience-specific piece less accurate. Legal, medical, financial, academic, employment, technical, and factual writing should preserve precision over style.

