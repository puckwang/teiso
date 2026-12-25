# teiso

English | [台灣中文](README.zh-tw.md)

*Teiso* (定礎, ていそ) is the laying of a cornerstone: everything built afterwards is aligned to it.

teiso is a set of Claude Code agent skills for docs-driven development: the coding agent changes the project docs first, implements against them, and checks that docs and code agree before merging. The goal is that someone new to the project can understand it from the docs alone, without reading the code.

> This is a personal project. It is not an official Anthropic project.

> The skills, and the docs and messages they produce, are written in Traditional Chinese (Taiwan).

## Quick start

```text
/plugin marketplace add puckwang/puck-orbit
/plugin install teiso@puck-orbit
```

To update, run `/plugin update teiso@puck-orbit`. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

Run `/teiso:init` in the project you want to adopt teiso, then describe changes as usual; the agent follows the [workflow](#workflow), updating the docs before the code.

## Core rules

| Rule | Meaning |
|---|---|
| Docs are the constitution | Code must not contradict the project docs |
| Always in sync | On the main branch the docs always match the implementation; when one side changes, the other changes on the same branch |
| No separate spec | Requirements go straight into the project docs (`README.md`, `docs/`); humans and agents read the same files |
| Concise | One fact in one place, the form follows the content, current state only |

See the [constitution](skills/canon/SKILL.md) for the full text and the [guide](skills/canon/guide.md) for practice.

## Workflow

The developer picks a review mode for each change:

```text
Review first: amend ─▶ human reviews docs ─▶ plan ─▶ build ─▶ verify ─▶ merge
Review after: amend ─▶ plan ─▶ build ─▶ verify ─▶ human reviews docs and code ─▶ merge
```

When a change touches the architecture or has more than one reasonable approach, `propose` runs before `amend`: the developer approves the design before the docs change. Paths for bug fixes, refactoring, corrections and doc cleanup are in the guide's [流程 (workflow)](skills/canon/guide.md#流程) section.

## Skills

| Skill | Purpose |
|---|---|
| `teiso:canon` | The constitution and guide; loaded before every other skill |
| `teiso:init` | Adopts teiso in a project; safe to re-run |
| `teiso:propose` | Explains the plan and asks the developer to approve it; also reviews a proposal |
| `teiso:amend` | Writes a requirement into the project docs |
| `teiso:write-docs` | Writes docs: picks a template and sections, keeps the prose plain and short |
| `teiso:plan` | Derives the implementation spec and breaks the work into small tasks, each verifiable on its own |
| `teiso:build` | Implements code and tests from the docs and tasks |
| `teiso:verify` | Checks that docs and implementation agree before merging |
| `teiso:tidy` | Restructures and edits docs without changing what they say |
| `teiso:adr` | Records the reasons for a decision and the rejected alternatives |

## What adoption adds to a project

| Item | Description |
|---|---|
| One marker line in the agent instruction file | In `CLAUDE.md` or `AGENTS.md`, stating that the project uses teiso |
| `.teiso/branches/` | Scratch space shared across sessions; added to `.gitignore`, never committed |
| `.teiso/changes/` | Change records: the decisions and implementation specs settled for each change; committed |

`init` creates no `docs/` or empty placeholder docs, and adds no docs to an existing project retroactively; docs grow with each change. The recommended doc layout is in the guide's [專案文件架構 (project doc layout)](skills/canon/guide.md#專案文件架構) section; templates and writing rules are in [`teiso:write-docs`](skills/write-docs/SKILL.md).

## Works well with

teiso depends on no other plugin. It uses these when installed and works without them:

| Plugin | Purpose | Install |
|---|---|---|
| [`concise`](https://github.com/puckwang/puck-orbit/tree/master/plugins/concise) | Keeps docs short: what to cut and what must stay | `/plugin install concise@puck-orbit` |
| [`figdoc`](https://github.com/puckwang/figdoc-skill) | Shows a `teiso:propose` proposal as an HTML page with text and diagrams | `/plugin install figdoc@puck-orbit` |
| [`ui-design-rules`](https://github.com/puckwang/puck-orbit/tree/master/plugins/ui-design-rules) | Design rules and a review process for changes to the UI. If it is missing, the agent asks you to install it; if you decline, it follows your conventions | `/plugin install ui-design-rules@puck-orbit` |

A project's own writing rules and design guidelines take precedence.

## License

[Apache-2.0](LICENSE). Files under `skills/write-docs/good-docs/` come from [The Good Docs Project](skills/write-docs/good-docs/SOURCE.md) under [MIT No Attribution](skills/write-docs/good-docs/LICENSE).
