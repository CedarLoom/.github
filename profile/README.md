<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CedarLoom/cedarloom/main/brand/cedarloom-dark.svg">
    <img src="https://raw.githubusercontent.com/CedarLoom/cedarloom/main/brand/cedarloom-light.svg" alt="CedarLoom" width="360">
  </picture>
</p>

[![Sponsor](https://img.shields.io/badge/Sponsor-eikelandin-db61a2?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/eikelandin)
[![Open source: MIT](https://img.shields.io/badge/open%20source-MIT-3da639?logo=opensourceinitiative&logoColor=white)](https://spdx.org/licenses/MIT.html)

CedarLoom is one plugin for Claude Code that makes the AI agent plan its work, test it and have it reviewed before it lands. Codex and Google Antigravity can use it too. It is for developers who hand coding tasks to an agent and want a small task to stay quick and a risky one to get a closer look.

## Try it

You need Claude Code 2.1.330 or later, Node.js ([versions](https://github.com/CedarLoom/cedarloom#requirements)), Git and the GitHub CLI. In a Claude Code session, run:

```text
/plugin marketplace add CedarLoom/cedarloom#stable
/plugin install cedarloom@cedarloom
```

`#stable` installs the latest release. Then run `/reload-plugins` or start a new session, and describe a task as you normally would. The agent picks how much planning, testing and review the task needs. Type `/cedarloom:` to see the commands, such as `/cedarloom:spec <task>` for a bigger task.

Optional, once per repository: run `/cedarloom:setup`. It proposes CedarLoom's settings, an `AGENTS.md` file with your project's commands and a dev container, and changes nothing until you approve.

In Codex, OpenAI's coding agent, install it from a shell with `codex plugin marketplace add CedarLoom/cedarloom@stable` and `codex plugin add cedarloom@cedarloom`. The [docs](https://cedarloom.github.io/cedarloom/) cover the features you switch in `cedarloom.json`, updates and the limits in Codex.

In Google Antigravity (`agy`), the plugin runs from a build folder you write from a clone ([Antigravity](https://github.com/CedarLoom/cedarloom#antigravity)).

## What you get

- Each task gets a plan, tests and a review sized to how much could go wrong.
- Your repositories get set up for agents (agent instruction files, a dev container) and kept up to date. You approve each change first.
- Optional: the watcher follows up on failed checks and review comments on your pull requests. It needs the plugin at user scope: `claude plugin install cedarloom@cedarloom --scope user`. Install the `cedarloom` command with `npm install --global @cedarloom/cli`, name each repository to watch with `cedarloom watch add <owner/repo> <path>` ([which repositories](https://github.com/CedarLoom/cedarloom/blob/main/docs/watcher.md#which-repositories)) and run `cedarloom start`. Set its `level` to `"b"` and it also has agents build the GitHub issues you label `cl:ready`, each change checked by a fresh reviewer; at the default level it leaves issues alone. It needs no app: workers run headless by default, and [Orca](https://github.com/stablyai/orca) is one optional runtime.

## Projects

| Project | What it is for |
| --- | --- |
| [Plugins](https://github.com/CedarLoom/cedarloom) ([docs](https://cedarloom.github.io/cedarloom/)) | The CedarLoom plugin for Claude Code, Codex and Antigravity, and the `cedarloom` command that runs the watcher. Start here. |
| [Directory](https://github.com/CedarLoom/directory) ([site](https://cedarloom.github.io/directory/)) | Find plugins, skills and other extensions for Claude Code, each with its source and a score whose method is public. |
| [Second Brain](https://github.com/CedarLoom/second-brain) | A local Markdown second brain for work, kept by your coding agent in Claude Code, Codex or Gemini CLI: notes, tasks, people and follow-ups. |
| [Track Record](https://github.com/CedarLoom/track-record) | In development, not ready to install yet: turns short weekly notes into evidence for a raise, promotion or review. |

Plugins for Orca:

| Plugin | What it shows |
| --- | --- |
| [orca-cedarloom](https://github.com/CedarLoom/orca-cedarloom) | The questions CedarLoom agents wait on you for, and whether your repositories' checks pass. |
| [orca-cswap](https://github.com/CedarLoom/orca-cswap) | Which Claude account is active and how close it is to its usage limits, for people who switch accounts with [claude-swap](https://github.com/realiti4/claude-swap). |
| [orca-ponytail](https://github.com/CedarLoom/orca-ponytail) | The shortcuts your agent left in the focused workspace with [Ponytail](https://github.com/DietrichGebert/ponytail), grouped by file and marked when out of date, and the Ponytail level new sessions start at. |
