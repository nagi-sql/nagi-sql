# Instructions for agents

## Branches

| Branch | Holds | Pull requests |
| --- | --- | --- |
| `main` | The latest release. SchemaStore serves `jsonschema/nagi.json` of `main` to every editor, so a merge reaches all users at once. | `LICENSE`, `README.md`, `.github/`, and corrections of the released schema |
| `next` | The next release. | Every change of `jsonschema/` that the latest release does not have: keys, values, defaults, deprecations, and descriptions of new behavior |

- `main` is the default branch, so `gh pr create` picks it. For a schema change, always pass the base: `gh pr create --base next`, from a branch cut from `origin/next`.
- Do not merge an unreleased schema change into `main`, not even one that only adds a key: the released nagi refuses the key that the editor then suggests.
- The check `released-schema` fails on a pull request to `main` that changes `jsonschema/`. The label `release-schema` lets it pass. **Add that label only when the user explicitly asks for it in this task**: for a release, or for a correction of the released schema. A failing check is not a reason to add it; change the base to `next` instead.
- Do not change or bypass the rulesets of `main` and `next`, do not weaken `.github/workflows/released-schema.yml`, and do not delete `next`.

## Keep `next` up to date

After a merge into `main`, merge `main` into `next` through a pull request (`--base next`) with a **merge commit**, not a squash. If `jsonschema/` conflicts, keep the unreleased changes of `next`.

## Release

Only when the user asks for the release:

1. Open a pull request from `next` to `main` and check that every schema change in it is in the release.
2. The user approves the label `release-schema`.
3. Merge with a **merge commit**, right before the release is tagged. Do not delete `next`.
