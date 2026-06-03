# Distribution

The best install path is not always the best discovery path. Installation should stay simple; distribution is where the awkward directory and marketplace stuff can live without turning the README into a tax form.

## Current Public Paths

- **Codex `$skill-installer`:** fastest setup from inside Codex.
- **GitHub CLI skill install:** best terminal path for pinned installs, e.g. `gh skill install RegionallyFamous/youish youish --agent codex --scope user --pin v0.3.12`.
- **Codex plugin marketplace source:** repo-backed plugin source via `codex plugin marketplace add RegionallyFamous/youish --ref v0.3.12`, then `codex plugin add youish@youish`.
- **Open skills CLI:** broader skill-ecosystem path via `npx skills add RegionallyFamous/youish`.
- **Release ZIP:** `youish-skill-v0.3.12.zip` is attached to the GitHub release for upload-style skill surfaces.
- **Terminal installer:** release-pinned by default, inspectable, no `sudo`, optional archive SHA verification, and useful when `$skill-installer` is unavailable.
- **Plugin ZIP:** `youish-plugin-v0.3.12.zip` is attached to the GitHub release for plugin packaging experiments and future plugin distribution paths.
- **Immutable GitHub releases:** enabled for the repo so published release assets cannot be silently replaced.

## Directory Status

Point-in-time status checked on June 2, 2026 before the Youish rename. Re-check after the renamed repo and release are public before citing this table in release notes, docs, or public posts because third-party directories move around.

| Directory | Status | Notes |
| --- | --- | --- |
| agentskill.sh | Recheck after rename | The old listing existed before the rename; confirm whether the new `RegionallyFamous / youish` listing appears. |
| skills.re | Recheck after rename | The old listing existed before the rename; resubmit or confirm `skills.re/skills/RegionallyFamous/youish/youish`. |
| Skillstore | Recheck after rename | The old submission was accepted for review; confirm whether the renamed repo needs a new submission. |
| AwesomeSkills.dev | Manual captcha required | The form accepts the GitHub URL, but Cloudflare Turnstile keeps the final submit disabled until a human solves it. |
| SkillsMD | Submitter email required | The site has a submit modal, but it asks for an email address. |
| OmniSkill | Blocked by site API | The submit API returned a 403 restricted-network response. |
| OpenAgentSkill | Blocked for now | The submit form requires at least 3 GitHub stars. |
| GitHub skill search | Not indexed yet | `gh skill preview RegionallyFamous/youish youish@v0.3.12` works, but `gh skill search youish --owner RegionallyFamous` returned no results immediately after release. |
| skills.sh | Not indexed yet | `npx skills add RegionallyFamous/youish` works, but `https://skills.sh/api/search?q=youish` returned no results immediately after release. |

## Plugin Direction

OpenAI currently frames skills as the authoring format and plugins as the reusable distribution unit for Codex workflows. Self-serve public plugin directory publishing is not available yet, so Youish ships checked plugin ZIPs, a repo marketplace file at `.agents/plugins/marketplace.json`, a root plugin manifest at `.codex-plugin/plugin.json`, and a one-command release builder while the public distribution path matures.

For release builds:

```bash
python3 scripts/build_release_assets.py --version 0.3.12
python3 scripts/check_release_assets.py dist/release-v0.3.12 --version 0.3.12
```

## Reference Links

- [OpenAI Codex skills](https://developers.openai.com/codex/skills)
- [OpenAI Codex plugins](https://developers.openai.com/codex/plugins)
- [OpenAI plugin build guide](https://developers.openai.com/codex/plugins/build)
- [GitHub CLI skill install](https://cli.github.com/manual/gh_skill_install)
- [agentskill.sh submit](https://agentskill.sh/submit)
- [agentskill.sh submit](https://agentskill.sh/submit)
- [skills.re](https://skills.re/)
- [Skillstore submit](https://skillstore.io/submit)
- [AwesomeSkills.dev submit](https://www.awesomeskills.dev/en/submit)
- [SkillsMD](https://skillsmd.dev/)
- [skills.sh docs](https://www.skills.sh/docs)
