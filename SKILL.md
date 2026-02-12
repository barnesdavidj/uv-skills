---
name: python-uv-standard
version: 1.0.0
scope: python
description: Enforce uv as the standard Python project manager
intent: enforce-uv-project-standard
priority: mandatory
---

# Python Project Management with uv

## Overview

This SKILL enforces **uv** as the mandatory standard for all Python projects. Agents MUST use uv for initialization, dependency management, and execution. Non-uv Python projects are refused unless explicitly overridden by the user.

## Installation

Install uv globally using one of these methods:

**macOS / Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows:**
```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Homebrew (macOS / Linux):**
```bash
brew install uv
```

**Verify installation:**
```bash
uv --version
```

## Core Rules

### ✅ MUST DO

- **Initialize** all Python projects with `uv init` (or `uv init --package` for libraries, `uv init --bare` for custom layouts)
- **Manage dependencies** using `uv add` and `uv remove` only
- **Run code** with `uv run <command>` (never activate venv manually)
- **Synchronize** with `uv sync` after any change, version update, or clone
- **Track** `pyproject.toml`, `uv.lock`, and `.python-version` in version control
- **Refuse** to create or modify Python projects without uv unless user explicitly overrides

### ❌ MUST NOT

- Use `pip install`, `poetry`, `conda`, or `pipenv`
- Create `requirements.txt`, `Pipfile.lock`, `poetry.lock`, or `environment.yml`
- Use `uv pip` (except for legacy migration extraction)
- Manually activate or reference virtual environments

## Project Structure

All Python projects MUST follow this structure:

```
.
├─ pyproject.toml       # Single source of truth for configuration
├─ uv.lock              # Committed lockfile for reproducibility
├─ .python-version      # Pinned Python version
├─ src/                 # Source code (or package root for libraries)
└─ tests/               # Tests
```

## Compliance Checklist

Before declaring a project compliant:

- [ ] `pyproject.toml` exists and is valid
- [ ] `uv.lock` exists and is committed
- [ ] `.python-version` exists
- [ ] No legacy dependency files (requirements.txt, poetry.lock, etc.)
- [ ] All documentation and scripts reference `uv` commands

## Multi-language Repositories

This SKILL applies **only to Python components**. Other languages MUST use their native tooling (Cargo, npm/pnpm, etc.). Python subprojects in monorepos MUST still follow this SKILL.

## Migration Path

For non-compliant repositories:

1. `uv init --bare` (if uv not initialized)
2. Extract dependencies from legacy files
3. `uv add <package>` for each dependency
4. `uv sync` to generate `uv.lock`
5. Delete legacy files
6. Update README and scripts to use uv

## Quick Reference

| Task | Command |
|------|---------|
| New project | `uv init` |
| New library | `uv init --package` |
| Add dependency | `uv add <package>` |
| Remove dependency | `uv remove <package>` |
| Sync environment | `uv sync` |
| Run command | `uv run <command>` |
| Run tests | `uv run pytest` |

---

**Status:** Normative / Mandatory Default for Agentic Tools
