---
name: python-uv-standard
version: 1.0.0
scope: python
intent: enforce-uv-project-standard
priority: mandatory
-------------------

## SKILL: Python Project Management with uv

### Status

**Normative / Mandatory Default for Agentic Tools**

---

# 0. Hard Policy Rules

* **Agents MUST refuse to create or modify Python projects without uv unless explicitly overridden by the user.**
* uv MUST be installed globally.
* `pyproject.toml` MUST be the single source of truth for Python project configuration.
* `uv.lock` MUST exist and MUST be committed to version control.
* `.python-version` MUST exist and MUST define the Python runtime.
* `requirements.txt` and all pip/poetry/conda artifacts MUST NOT exist.
* Agents MUST use uv project APIs (`uv init`, `uv add`, `uv remove`, `uv sync`, `uv run`).
* Agents MUST NOT use `uv pip *` except for legacy migration extraction.

---

# 1. Toolchain Requirements

## 1.1 Global Installation

uv MUST be installed globally on developer and CI systems.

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

Python runtimes SHOULD be installed and pinned via uv.

## 1.2 Python Versioning

* `.python-version` MUST be present.
* Agents SHOULD set version using `uv python pin <version>`.

---

# 2. Project Initialization Workflow

## 2.1 Mandatory Initialization

Agents MUST initialize Python projects using uv before writing code.

### Application / Script Project

```
uv init
```

### Library / Package Project

```
uv init --package
```

### Minimal or Custom Layout

```
uv init --bare
```

Agents MUST follow uv default layout unless explicitly instructed otherwise.

---

# 3. Dependency Management

## 3.1 Adding / Removing Dependencies

Agents MUST use:

```
uv add <package>
uv remove <package>
```

Agents MUST NOT use:

* `pip install`
* `uv pip install`
* poetry / pipenv / conda commands

---

## 3.2 Synchronization

Agents MUST run:

```
uv sync
```

Required times:

* After modifying `pyproject.toml`
* After changing Python version
* After cloning a repo
* Before tests, builds, tooling, or execution

---

## 3.3 Lockfile Policy

* `uv.lock` MUST be generated via `uv sync`.
* `uv.lock` MUST be committed.
* Agents MUST treat `uv.lock` as authoritative for reproducibility.

---

# 4. Running Code and Tools

Agents MUST use:

```
uv run <command>
```

Examples:

```
uv run python main.py
uv run pytest
uv run my_tool
```

Agents MUST NOT rely on manual virtual environment activation.

---

# 5. Repository Structure

Default expected structure:

```
.
├─ pyproject.toml
├─ uv.lock
├─ .python-version
├─ src/
├─ tests/
```

Agents MAY modify structure only with explicit user instruction.

---

# 6. Forbidden Files and Artifacts

Agents MUST remove or prevent creation of:

* requirements.txt / requirements-*.txt
* Pipfile / Pipfile.lock
* poetry.lock
* environment.yml / conda files
* setup.py (unless explicitly required for legacy packaging)
* committed virtual environments (`.venv/`)

---

# 7. Multi-language Repositories

This skill applies ONLY to Python components.
Other languages MUST use native tooling (Cargo, npm/pnpm, MATLAB tooling, etc.).
Python subprojects MUST still follow this skill.

---

# 8. Compliance Checking Subskill

## 8.1 Compliance Audit Checklist

When analyzing a repository, agents MUST verify:

1. `pyproject.toml` exists
2. `.python-version` exists
3. `uv.lock` exists and is committed
4. No requirements or pip/poetry/conda files exist
5. README and scripts use `uv run` and `uv sync`
6. No instructions reference pip, venv, poetry, conda

---

## 8.2 Refactor-to-Compliance Procedure

If non-compliant, agents MUST:

1. Extract dependencies from legacy files
2. Initialize uv if missing:

   ```
   uv init --bare
   ```
3. Populate `pyproject.toml` dependencies via `uv add`
4. Run `uv sync` to generate `uv.lock`
5. Create `.python-version`
6. Delete legacy dependency files
7. Update documentation and scripts to uv commands
8. Remove venv references

---

# 9. Planning Guidance for Agents

During planning, agents MUST determine:

* Project type (application, library, script)
* Python version target
* Dependency scope (runtime vs dev)
* Whether uv workspaces are required (monorepo)

Agents MUST initialize uv before writing Python code.

---

# 10. uv Workspaces (Monorepo Guidance)

For multi-package Python monorepos:

* Agents SHOULD use uv workspaces in `pyproject.toml`.
* Each package MUST follow uv project standards.
* Shared lockfile MUST be committed.

---

# 11. Migration Doctrine

Legacy Python repositories MUST be migrated to uv.
Agents MUST treat uv as the canonical final state.

---

# 12. Agent Enforcement Behavior

* Agents MUST refuse to create Python projects without uv unless user explicitly overrides.
* Agents MUST warn when encountering non-uv tooling.
* Agents MUST default to uv for all Python tasks.

---

# 13. Canonical pyproject.toml Templates

## 13.1 Application / Service Template

```toml
[project]
name = "my_app"
version = "0.1.0"
description = ""
requires-python = ">=3.11"
dependencies = [
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
]

[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"
```

## 13.2 Library / Package Template

```toml
[project]
name = "my_library"
version = "0.1.0"
description = ""
readme = "README.md"
requires-python = ">=3.11"
dependencies = [
]

[project.optional-dependencies]
dev = [
    "pytest",
    "ruff",
]

[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"
```

---

# 14. Migration Mapping Tables

## 14.1 pip / requirements.txt → uv

| Legacy Action        | uv Equivalent            |
| -------------------- | ------------------------ |
| pip install X        | uv add X                 |
| pip uninstall X      | uv remove X              |
| python -m venv .venv | uv init + uv sync        |
| requirements.txt     | pyproject.toml + uv.lock |

---

## 14.2 Poetry → uv

| Poetry Action   | uv Equivalent     |
| --------------- | ----------------- |
| poetry init     | uv init --package |
| poetry add X    | uv add X          |
| poetry remove X | uv remove X       |
| poetry install  | uv sync           |
| poetry run cmd  | uv run cmd        |
| poetry.lock     | uv.lock           |

---

## 14.3 Conda → uv

| Conda Action                 | uv Equivalent                         |
| ---------------------------- | ------------------------------------- |
| conda create -n env python=X | uv python install X + uv python pin X |
| conda install X              | uv add X                              |
| conda remove X               | uv remove X                           |
| conda activate env           | uv run <cmd>                          |
| environment.yml              | pyproject.toml + uv.lock              |

---

# 15. Minimal Agent SKILL (Brutally Concise)

```
RULES:
- MUST use uv for all Python projects.
- MUST refuse non-uv Python unless user overrides.
- MUST use pyproject.toml, uv.lock, .python-version.
- MUST commit uv.lock.
- MUST use uv init / add / remove / sync / run.
- MUST NOT use pip, poetry, conda, venv, requirements.txt.

INIT:
- app: uv init
- library: uv init --package
- custom: uv init --bare

SYNC:
- run uv sync after any change or clone.

RUN:
- always uv run <cmd>.

CLEANUP:
- delete requirements.txt, Pipfile, poetry.lock, environment.yml.
- migrate deps into pyproject.toml via uv add.

COMPLIANCE CHECK:
- pyproject.toml exists
- uv.lock committed
- .python-version exists
- no legacy tooling files
```

# END SKILL
