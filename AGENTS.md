## Commands

- No build, tests or CI. Changed-files check, run before every push: `git diff --check origin/main...HEAD`.

<!-- cedarloom start -->
- Before changing this repository, working on its issues or pull requests, or researching two or more items: load `cl-workflow:workflow` when the cl-workflow plugin is installed, except `/cl-workflow:lite`, whose gate loads it.
- The risk class of a change sets the workflow depth, the review loop and the model; the workflow skill holds the mapping. Repo rules in `AGENTS.md` names what is critical or elevated here beyond the generic classes.
- Open questions go, with your recommendations, where the task brief sends them, else into one issue per task in the issue tracker the project names, else the report. Only while the user allows terminal questions, ask with the question tool (Claude Code: `AskUserQuestion`) instead: one decision per question, related ones in one call.
- Before every push, after your last edit: run the changed-files check that Commands names. Never use `--no-verify`.
- main stays releasable. A red main is fixed before anything else merges.
- Name in one line of the report what you left out as speculative.
- A new dependency needs recent releases and a size that fits, and the pull request names it and why; a few own lines beat one.
- Code your change writes keeps the repository's layers (imports point down, never up), clear module boundaries and interfaces, one source of truth, and names and structure a reader follows without the history. Code that gets a test takes the time, randomness and I/O it uses as parameters.
- Dead code or a structural problem found outside the task becomes, only where the task brief allows issues, an issue whose text holds "maintenance pass", in the tracker the project names unless an open issue there already names it; otherwise a line in the report.
- Tests follow the Tests section of `AGENTS.md`.
- UI code follows the styleguide and tokens that Pointers links: use a token wherever one covers the role.
- Every change considers the targets under Every change considers. Before changing an area with a footgun doc, read that doc.
<!-- cedarloom end -->

## Every change considers

- The organization profile (`profile/README.md`) and the defaults every CedarLoom repository without its own copy inherits: `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` and `.github/FUNDING.yml`.

## Pointers

- `docs/agents/`: the project bots (`bots.md`) and extra worker rules (`worker-rules.md`).
- Issue tracker: GitHub Issues of CedarLoom/.github. The `cl:*` labels steer agent work; `gh label list` shows what each means.
- Commit subjects and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/), as `CONTRIBUTING.md` says.
