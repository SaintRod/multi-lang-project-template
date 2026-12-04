---
name: creating-data-projects
description: >-
  Use when creating a data-analysis project structure for R, Python,
  Julia, or an undecided language
---

# Creating data projects

Create the directory structure below with shell commands. This skill
does not need the template repository or its scripts.

## Inputs

Identify the target directory, operating system, and language. Ask for
the target if it is unclear. The target must already exist. If it does
not, ask the user to create it or choose another directory.

Accept R, Python, Julia, or an undecided language. Match language names
without regard to case. If the user has not selected a language, use
the undecided option. If the user names another language, ask which
test directory they want and use only the universal ignore patterns.

## Structure

Create these directories beneath the target:

```text
config
data/input
data/output
documentation
handoffs
notebooks
plans
research
scripts
src
```

For R and Python, create `tests`. For Julia, create `test`. If the
language is undecided, create both. Create `.gitignore`, `LICENSE`,
and `README.md` if they do not exist. Do not overwrite existing files.

## Ignore patterns

Add each universal pattern as a separate line in `.gitignore`:

```gitignore
.env
.env.*
!.env.example
/.roborev/
.DS_Store
Thumbs.db
Desktop.ini
.vscode/
.idea/
*.swp
*.log
```

Add the matching language patterns for a selected language. Do not
add a language block when the language is undecided or unsupported.

R:

```gitignore
.Renviron
.Rproj.user/
.Rhistory
.RData
.Ruserdata
```

Python:

```gitignore
__pycache__/
*.py[cod]
.venv/
venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/
.ipynb_checkpoints/
*.egg-info/
dist/
build/
```

Julia:

```gitignore
*.jl.cov
*.jl.mem
```

Keep existing `.gitignore` content. Add only patterns that are not
already present as complete lines. If the existing file has no final
newline, add one before appending. Running the skill again must not
add duplicate patterns.

## Execution

Use Bash on Linux and PowerShell on Windows. On macOS, adapt the Linux
instructions to the available shell. Quote paths and treat them as
literal values, including paths with spaces or wildcard characters.
Use commands that create missing directories without removing existing
content. Stop and report an error if a required path is blocked or a
filesystem operation fails.

Do not create language-specific files, including `.Renviron`. Do not
initialize `renv`, run package managers, or install dependencies. An
ignore entry for `.Renviron` does not create that file.

If shell or filesystem access is unavailable, explain the limit and
provide commands for the user to run. After execution, inspect the
result and report the target, created structure, and any failures.
Do not claim success without checking the result.
