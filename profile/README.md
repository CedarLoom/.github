<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CedarLoom/cedarloom/main/brand/cedarloom-dark.svg">
    <img src="https://raw.githubusercontent.com/CedarLoom/cedarloom/main/brand/cedarloom-light.svg" alt="CedarLoom" width="360">
  </picture>
</p>

[![Sponsor](https://img.shields.io/badge/Sponsor-eikelandin-db61a2?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/eikelandin)
[![Open source: MIT](https://img.shields.io/badge/open%20source-MIT-3da639?logo=opensourceinitiative&logoColor=white)](https://spdx.org/licenses/MIT.html)

CedarLoom is a set of plugins for Claude Code that make the AI agent plan its work, test it and have it reviewed before it lands. It is for developers who hand coding tasks to an agent and want a small task to stay quick and a risky one to get a closer look.

## Try it

You need Claude Code 2.1.330 or later, Node.js ([versions](https://github.com/CedarLoom/cedarloom#requirements)), Git and the GitHub CLI. In a Claude Code session, run:

```text
/plugin marketplace add CedarLoom/cedarloom#stable
/plugin install cedarloom@cedarloom
```

`#stable` installs the latest release. Then run `/reload-plugins` or start a new session, and describe a task as you normally would. The agent picks how much planning, testing and review the task needs. Type `/cl-workflow:` to see the commands, such as `/cl-workflow:plan <task>` for a bigger task.

The [docs](https://cedarloom.github.io/cedarloom/) cover installing single plugins, updates and using the plugins in Codex, OpenAI's coding agent.

## What you get

- Each task gets a plan, tests and a review sized to how much could go wrong.
- Your repositories get set up for agents (agent instruction files, a dev container) and kept up to date. You approve each change first.
- Optional: a bot per project picks up the GitHub issues you label `cl:ready-for-agent`, has agents do the work and has each pull request reviewed. It runs in [Orca](https://github.com/stablyai/orca), an app for running coding agents.

## Projects

| Project | What it is for |
| --- | --- |
| [Plugins](https://github.com/CedarLoom/cedarloom) ([docs](https://cedarloom.github.io/cedarloom/)) | The CedarLoom plugins for Claude Code. Start here. |
| [App](https://github.com/CedarLoom/app) ([site](https://cedarloom.github.io/app/)) | An optional command line and local web page to design and check the settings your project gives the CedarLoom plugins. |
| [Directory](https://github.com/CedarLoom/directory) ([site](https://cedarloom.github.io/directory/)) | Find plugins, skills and other extensions for Claude Code, each with its source and a score whose method is public. |

Plugins for Orca:

| Plugin | What it shows |
| --- | --- |
| [orca-cedarloom](https://github.com/CedarLoom/orca-cedarloom) | The questions CedarLoom agents wait on you for, and whether your repositories' checks pass. |
| [orca-cswap](https://github.com/CedarLoom/orca-cswap) | Which Claude account is active and how close it is to its usage limits, for people who switch accounts with [claude-swap](https://github.com/realiti4/claude-swap). |
| [orca-ponytail](https://github.com/CedarLoom/orca-ponytail) | Planned, no code yet: the shortcuts your agent took with [Ponytail](https://github.com/DietrichGebert/ponytail), and how strict Ponytail is set. |
