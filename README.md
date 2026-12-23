# CedarLoom .github

[![Sponsor](https://img.shields.io/badge/Sponsor-eikelandin-db61a2?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/eikelandin)

The CedarLoom organization profile (`profile/README.md`), the default community files for every CedarLoom repository, and the reusable workflows the plugin repositories call.

## Default community files

GitHub applies these files to every CedarLoom repository that does not define its own copy:

- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md` and `SUPPORT.md`.
- `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/` (`bug.yml`, `feature.yml`, `question.yml`, `work.md`, `config.yml`) and `.github/FUNDING.yml`.

## Reusable workflows

| Workflow | What it runs | Caller job |
| --- | --- | --- |
| `reusable-orca-plugin-checks.yml` | REUSE, Markdown lint (with a `.markdownlint-cli2.jsonc`), typecheck, Oxlint and the `orca plugin` validate, check and test; installs with pnpm when the caller has a `pnpm-lock.yaml`, else with npm | `plugin` |
| `reusable-branch-rules.yml` | What the commits and files of a pull request break of the base's branch rules, with the script the CedarLoom watcher runs; the host's own file limits and branch name rules are not checked, as the host judges them at the push; the job needs `contents`, `pull-requests`, `checks`, `statuses` and `actions` read | `branch-rules` |

The gates (workflow lint, zizmor, dependency review, Conventional Commits title, em dash and emoji) and CodeQL are not here: callers use `gates.yml` and `codeql.yml` of [LandinHaus/workflows](https://github.com/LandinHaus/workflows) from their `ci.yml`.

A caller's required check is its job `check`, which lists `plugin` in `needs`. `branch-rules` stays out of it: the host enforces the rules at the merge, and the job names them earlier. `.github/workflows/ci.yml` audits this repository's own workflows through the shared gates.

Callers pin a workflow to the commit SHA of a version tag, with the version as a comment: `uses: CedarLoom/.github/.github/workflows/reusable-orca-plugin-checks.yml@<sha> # v3.0.0`. Dependabot in each caller bumps the pin to the newest tag. After a change here merges, tag the merge commit with the next version (`git tag -a v3.1.0 -m v3.1.0 && git push origin v3.1.0`): a change that needs an edit in the callers, such as a new required input or a renamed job, takes the next major version.

Scorecard stays in each repository: publishing its results limits the workflow that runs it. Releases run the shared `release-please.yml` and `finish-release` of [LandinHaus/workflows](https://github.com/LandinHaus/workflows), by the [release process](https://github.com/LandinHaus/handbook/blob/main/docs/decisions/0020-release-process.md).
