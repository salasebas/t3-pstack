# Maintain the personal T3 plugin

Keep `main` aligned with `chhoumann/t3-pstack:main`. Install from `personal`. Send changes to `personal` through a pull request in this fork.

## What to preserve

- One explicit Interrogate target runs a fresh reviewer, even on the author's model. Block if unavailable. Keep multi-family panels, Arena judging and separate Thermos briefs.
- Keep [Poteto Mode's authorization limits](plugins/pstack/skills/poteto-mode/SKILL.md#autonomy) and reviewer permissions. Keep model choices and automatic routing in the machine's [model sheet](docs/SETUP.md#model-sheet).

## Update

1. Check the remotes and working tree. Fetch both repos. Fast-forward the fork's `main` to upstream. Stop on divergence.
2. Compare both sides since their merge base. If `personal` already contains `main`, no sync PR is needed. Otherwise merge `main` on a branch from `personal`. Drop patches upstream now covers. If a conflict changes a personal choice, show both behaviors and recommend one.
3. Review installer, hook, permission and dependency changes before trusting the update. Follow the [sync boundary](CONTRIBUTING.md#the-sync-boundary) and [run the checks](CONTRIBUTING.md#before-you-open-a-pr).
4. Open or update the fork PR against `personal` with the differences kept and removed. Install only a verified, merged revision through the [skills setup](https://github.com/salasebas/skills/blob/main/AGENTS.md). Keep the existing installation while review is pending.
