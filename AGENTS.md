# Maintain the personal T3 plugin

Use `chhoumann/t3-pstack` as upstream. Keep `salasebas/t3-pstack:main` identical to upstream main. Use `personal` for installation and all personal changes. Never open a PR from personal to upstream or merge personal into main.

## Personal behavior

One explicit `interrogate reviewers` target runs a fresh reviewer even when the author uses that model. A failed dispatch blocks review. Preserve the default panel, multi-family checks for lists, independent Arena judging, and separate Thermos briefs. Keep model IDs and effort in the machine's [model sheet](docs/SETUP.md#model-sheet).

## Sync on a setup update

1. Check both remotes and the working tree. Preserve unrelated work. Fetch both remotes, record the previous personal SHA and fast-forward the fork's main to upstream main. Stop if main has diverged.
2. Compare the incoming changes and the personal changes from their merge base. Merge the new main into a temporary branch from the previous personal SHA. If personal already contains that main, skip the merge.
3. Preserve the behavior above. Drop redundant patches when upstream covers the same cases. For changes to derived text, follow [the sync boundary](CONTRIBUTING.md#the-sync-boundary) and change the matching substitution. Ask only if a conflict changes a personal choice. Show both behaviors and recommend one.
4. Run the checks in [Contributing](CONTRIBUTING.md#before-you-open-a-pr), including the model sheet tests and generator check. Check the final diff against main for unexpected changes. On failure leave personal and the installed plugin untouched.
5. Fast-forward personal to the verified commit. Push without force only to the fork. If the remote moved, reconcile and retest. Return to personal before installation. Report the two SHAs, changes kept or removed, and unresolved decisions.

Use the [skills setup](https://github.com/salasebas/skills/blob/main/AGENTS.md) for machine updates. Syncing the repository alone does not authorize an installation.
