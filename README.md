# Personal Agent Skills

A personal collection of skills for recurring development tasks and prompts for one-time project setup.
Use them at your own risk.

## Table of Contents

- [Skills](#skills)
  - [GitHub workflow](#github-workflow)
  - [Writing docs](#writing-docs)
- [Prompts](#prompts)
  - [Set up GitHub Actions](#set-up-github-actions)
- [Contributing](AGENTS.md#contributing)

## Skills

Run the install command from the root of your target project. If prompted, select the agents that should use the skill.
[Skills CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

### GitHub workflow

[GitHub workflow](skills/github-workflow/SKILL.md) covers `<type>/<short-name>` branches, Conventional Commits,
local checks, and pull requests into `main`.

```bash
npx skills add nikitakiselev/agent-skills --skill github-workflow
```

### Writing docs

[Writing docs](skills/writing-docs/SKILL.md) uses plain language, defaults to English, and limits documentation
source lines to 120 characters.

```bash
npx skills add nikitakiselev/agent-skills --skill writing-docs
```

## Prompts

Open the target project in your agent and provide the prompt file or paste its text into the session.

### Set up GitHub Actions

[Set up GitHub Actions](prompts/setup-github-actions.md) configures CI, Release Please, and release assets.
It covers when to skip builds and tests and how to deploy when the project defines a target.

Copy this prompt into an agent that can access this repository.

```text
Set up GitHub Actions for the current project by following this guide.
https://raw.githubusercontent.com/nikitakiselev/agent-skills/main/prompts/setup-github-actions.md
```
