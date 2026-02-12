# uv-skills

Claude SKILLs for Python project management with [uv](https://github.com/astral-sh/uv).

## What is a SKILL?

A [SKILL](https://code.claude.com/docs/en/skills) is a reusable instruction set that guides Claude agents on how to handle specific tasks. SKILLs are written in Markdown and define rules, workflows, and best practices.

## What's in this repo?

- **SKILL.md**: The canonical SKILL for enforcing uv as the standard Python package manager
  - Enforces best practices: `pyproject.toml`, `uv.lock`, `.python-version`
  - Instructs agents to refuse non-uv Python projects
  - Provides migration guidance for legacy projects

## How to use

1. Copy `SKILL.md` into your Claude Projects or AI development workspace
2. Reference it in your project context when working with agentic tools
3. Share with teams to ensure consistent Python project standards

## Key principles

- **uv only**: No pip, poetry, conda, or requirements.txt
- **Single source of truth**: `pyproject.toml` for all configuration
- **Lock files matter**: Commit `uv.lock` for reproducibility
- **Version pinning**: Use `.python-version` to pin Python runtime

For more details, see [SKILL.md](SKILL.md).