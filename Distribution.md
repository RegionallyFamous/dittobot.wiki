# Distribution

The best install path is not always the best discovery path. Installation should stay simple; distribution is where the awkward directory and marketplace stuff can live without turning the README into a tax form.

## Current Public Paths

- **Codex `$skill-installer`:** fastest setup from inside Codex.
- **GitHub CLI skill install:** best terminal path for pinned installs, e.g. `gh skill install RegionallyFamous/dittobot dittobot --agent codex --scope user --pin v0.2.7`.
- **Codex plugin marketplace source:** repo-backed plugin source via `codex plugin marketplace add RegionallyFamous/dittobot --ref v0.2.7`, then `codex plugin add dittobot@dittobot`.
- **Open skills CLI:** broader skill-ecosystem path via `npx skills add RegionallyFamous/dittobot`.
- **Release ZIP:** `dittobot-skill-v0.2.7.zip` is attached to the GitHub release for upload-style skill surfaces.
- **Terminal installer:** release-pinned by default, inspectable, no `sudo`, optional archive SHA verification, and useful when `$skill-installer` is unavailable.
- **Plugin ZIP:** `dittobot-plugin-v0.2.7.zip` is attached to the GitHub release for plugin packaging experiments and future plugin distribution paths.
- **Immutable GitHub releases:** enabled for the repo so published release assets cannot be silently replaced.

## Directory Status

Point-in-time status checked on June 2, 2026. Re-check before citing this table in release notes, docs, or public posts because third-party directories move around.

| Directory | Status | Notes |
| --- | --- | --- |
| agentskill.sh | Live | Imported from GitHub and appears in search as `RegionallyFamous / dittobot` with a quality score of 100. |
| skills.re | Live | Submitted from GitHub and listed at `skills.re/skills/RegionallyFamous/dittobot/dittobot`. |
| Skillstore | Processing | Submission accepted; security audit/review workflow started with one estimated skill. |
| AwesomeSkills.dev | Manual captcha required | The form accepts the GitHub URL, but Cloudflare Turnstile keeps the final submit disabled until a human solves it. |
| SkillsMD | Submitter email required | The site has a submit modal, but it asks for an email address. |
| OmniSkill | Blocked by site API | The submit API returned a 403 restricted-network response. |
| OpenAgentSkill | Blocked for now | The submit form requires at least 3 GitHub stars. |
| skills.sh | Usage-indexed | Best path is to let installs index it via `npx skills add RegionallyFamous/dittobot`. Add repo customization when the listing is active. |

## Plugin Direction

OpenAI currently frames skills as the authoring format and plugins as the reusable distribution unit for Codex workflows. Self-serve public plugin directory publishing is not available yet, so Dittobot ships checked plugin ZIPs, a repo marketplace file at `.agents/plugins/marketplace.json`, a root plugin manifest at `.codex-plugin/plugin.json`, and a one-command release builder while the public distribution path matures.

For release builds:

```bash
python3 scripts/build_release_assets.py --version 0.2.7
python3 scripts/check_release_assets.py dist/release-v0.2.7 --version 0.2.7
```

## Reference Links

- [OpenAI Codex skills](https://developers.openai.com/codex/skills)
- [OpenAI Codex plugins](https://developers.openai.com/codex/plugins)
- [OpenAI plugin build guide](https://developers.openai.com/codex/plugins/build)
- [GitHub CLI skill install](https://cli.github.com/manual/gh_skill_install)
- [agentskill.sh submit](https://agentskill.sh/submit)
- [agentskill.sh Dittobot listing](https://agentskill.sh/@regionallyfamous/dittobot)
- [skills.re Dittobot listing](https://skills.re/skills/RegionallyFamous/dittobot/dittobot)
- [Skillstore submit](https://skillstore.io/submit)
- [AwesomeSkills.dev submit](https://www.awesomeskills.dev/en/submit)
- [SkillsMD](https://skillsmd.dev/)
- [skills.sh docs](https://www.skills.sh/docs)
