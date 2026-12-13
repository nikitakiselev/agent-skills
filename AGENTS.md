# Repository instructions

## GitHub workflow

Read and apply [`github-prs`](skills/github-prs/SKILL.md) when working with branches, commits, or pull requests
in this repository. Submit changes to `main` through a pull request.

## Documentation

Before writing, editing, or reviewing documentation in this repository, read and apply
[`writing-docs`](skills/writing-docs/SKILL.md).

## Contributing

- Check existing skills and prompts for duplicates, overlap, and conflicting instructions.
- Write the file and its description in English.
- Choose a short, descriptive name using lowercase words separated by hyphens.
- Add a subsection under [Skills](README.md#skills) or [Prompts](README.md#prompts) with a file link
  and a short description.

### Creating a skill

- Create `skills/<name>/SKILL.md`. Keep the name at or below 64 characters and match the directory to the `name` field.
- Include an `npx skills add` command for project-local installation.

### Creating a prompt

- Create `prompts/<name>.md`. State what the agent should do and how it should check the result.
- Include a short request the user can copy into their agent, with a link to the raw Markdown file.
