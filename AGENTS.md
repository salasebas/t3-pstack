# Maintain the personal T3 plugin

Keep `main` aligned with `chhoumann/t3-pstack:main`. Install from `personal`. Preserve [single-model panels](docs/SETUP.md#model-sheet) without changing the shipped defaults.

1. Verify the remotes and clean working tree. Fast-forward `main` to upstream. Stop on divergence.
2. If `personal` lacks the new commits, merge `main` on a branch from `personal`. Preserve both sets of changes and keep upstream wording wherever possible. Drop a personal patch only when upstream covers its full intent. Check related instructions for contradictions even when Git merges them cleanly. If the behaviors conflict or the intended result is unclear, explain both options, recommend one and ask the user before choosing.
3. Review installer, hook, permission and dependency changes. Follow the [sync boundary](CONTRIBUTING.md#the-sync-boundary) and [run the checks](CONTRIBUTING.md#before-you-open-a-pr).
4. Send changes through a fork PR against `personal`. Report which differences remain. Keep the current installation until the PR merges and the user requests a [setup update](https://github.com/salasebas/skills/blob/main/AGENTS.md).
