# Dittobot Wiki

This wiki holds the operational material for Dittobot so the repo README can stay focused on why the skill matters and what it looks like in process.

Dittobot's public promise is simple: paste messy writing and get a tighter version that still sounds like the writer. The pages here cover the mechanics behind that promise.

## Pages

If you only want rewrites, use [Install](Install). If you want to inspect the quality claims, start with [Validation](Validation), [Dittobot Lab](Dittobot-Lab), and [Voice Profiles](Voice-Profiles).

- [Install](Install): one-line install, pinned installs, release ZIPs, clone, symlink, copy install, verify, and local package builds.
- [Distribution](Distribution): directory listings, release assets, plugin packaging direction, and third-party discovery status.
- [Validation](Validation): deterministic regression checks, compile checks, install checks, and expected results.
- [Dittobot Lab](Dittobot-Lab): model-free rewrite audits, rewrite reports, case scaffolding, and local probes.
- [Voice Profiles](Voice-Profiles): reusable taste profiles, fact fences, and boundary rules.
- [Privacy And Fixtures](Privacy-And-Fixtures): redacting bad rewrites and keeping private drafts out of public tests.
- [Live Eval And Scorecards](Live-Eval-And-Scorecards): optional model smoke tests, replay, reports, and public scorecards.
- [Release Checklist](Release-Checklist): the practical sequence for validating, packaging, tagging, and releasing.

## Principle

Keep normal Dittobot use light. The scripts and pages here are for maintainers, testers, and people turning real failures into regression coverage. Most users should only need:

```text
Use $dittobot on this:

[paste the messy draft]
```
