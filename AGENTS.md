# sonsoficarus.org

Band website. Deployed via GitHub Pages from `master`.

## Deployment

To deploy changes to the live site:

1. Commit changes on a new branch (short imperative commit message, matching repo style)
2. Push the branch to origin
3. Create a PR with `gh pr create`

Do not merge — the user handles merging by default. Only merge if the user explicitly asks (repo history uses merge commits, so `gh pr merge <number> --merge`).

## Notes

- `gt/` is a standalone single-file browser tuner (guitar/bass). It is fully self-contained; deploy like any other page change.
