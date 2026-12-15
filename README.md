# CedarLoom .github

The CedarLoom organization profile (`profile/README.md`), the default community files for every CedarLoom repository, and the reusable workflows the plugin repositories call.

## Reusable workflows

| Workflow | What it runs | Caller job |
| --- | --- | --- |
| `reusable-orca-plugin-checks.yml` | actionlint, REUSE, zizmor, forbidden characters, Markdown lint (with a `.markdownlint-cli2.jsonc`), typecheck, Oxlint and the `orca plugin` validate, check and test, plus dependency review; installs with pnpm when the caller has a `pnpm-lock.yaml`, else with npm | `checks` |
| `reusable-pr-title.yml` | Conventional Commits title check | `conventional` |
| `reusable-codeql.yml` | CodeQL, `security-and-quality` suite | `analyze` |

A required check of a caller is named `<caller job> / <called job>`, for example `checks / checks`.

Callers pin a workflow to the commit SHA of a version tag, with the version as a comment: `uses: CedarLoom/.github/.github/workflows/reusable-pr-title.yml@<sha> # v1.0.0`. Dependabot in each caller bumps the pin to the newest tag. After a change here merges, tag the merge commit with the next version (`git tag -a v1.1.0 -m v1.1.0 && git push origin v1.1.0`): a change that needs an edit in the callers, such as a new required input or a renamed job, takes the next major version.

Scorecard stays in each repository: publishing its results limits the workflow that runs it. Releases run the shared `release-please.yml` and `finish-release` of [LandinHaus/workflows](https://github.com/LandinHaus/workflows), by the [release process](https://github.com/LandinHaus/handbook/blob/main/docs/decisions/0020-release-process.md).
