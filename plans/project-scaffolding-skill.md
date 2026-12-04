---
date: 2026-12-04
status: open
---

# Purpose

Create a portable skill for a data-analysis project structure and explain
how to install it. The design is in
`research/project-scaffolding-skill.md`. Use the
`superpowers:executing-plans` skill when implementing this plan.

The skill is `skills/creating-data-projects/SKILL.md`. It will give agents
the directory and ignore patterns they need without using this repository
or its scripts. The README will explain `npx skills add` and Claude
Desktop installation. The existing scripts and their behavior are out of
scope.

The selected behavior is to require an existing target directory, as the
current scripts do. If the target is missing, ask the user to create it or
provide another path. If shell or filesystem access is unavailable, report
the limit and provide instructions rather than claim success.

Use the Agent Skills standard fields `name` and `description`. Provide
Linux and Windows guidance. macOS agents can adapt the Linux guidance, but
macOS is not a tested platform guarantee. Do not initialize `renv`, create
`.Renviron`, or install language dependencies.

Risks: the standalone skill can drift from the scripts, and agent output
can vary. Review behavior with and without the skill. Do not claim a
platform passed if its environment or authentication is unavailable.
`pwsh` was not on PATH when this plan was written.

The status edits below show the front matter as it exists on the plan
date. If execution occurs on a later date, also add or update `updated`
with that date as required by the repository instructions.

# Tasks

- [ ] Task 1: start the plan
  - File: `plans/project-scaffolding-skill.md`
  - Lines: 1-4 (anchor: `status: open`)
  - Change: mark this plan in progress
  - Before:
    ```yaml
    ---
    date: 2026-12-04
    status: open
    ---
    ```
  - After:
    ```yaml
    ---
    date: 2026-12-04
    status: in-progress
    ---
    ```
  - Expected result: the plan records that implementation has started
  - Validate: `git diff -- plans/project-scaffolding-skill.md` shows the
    status change

- [ ] Task 2: start the research
  [after: 1]
  - File: `research/project-scaffolding-skill.md`
  - Lines: 1-4 (anchor: `status: open`)
  - Change: mark the research in progress
  - Before:
    ```yaml
    ---
    date: 2026-12-04
    status: open
    ---
    ```
  - After:
    ```yaml
    ---
    date: 2026-12-04
    status: in-progress
    ---
    ```
  - Expected result: the research records that implementation has started
  - Validate: `git diff -- research/project-scaffolding-skill.md` shows the
    status change

- [ ] Task 3: establish a baseline without the skill
  [after: 2]
  - Command:
    ```bash
    claude --safe-mode --strict-mcp-config --tools "" -p \
      'Give shell commands for data-analysis projects in existing scratch
    directories: Linux $TMPDIR/skill-eval-r with R, Linux
    $TMPDIR/skill-eval-none with no language, Linux $TMPDIR/skill-eval-py
    with Python, and Windows $env:TEMP\skill-eval-jl with Julia. Preserve
    existing files and do not install dependencies. Explain what happens
    if the target is missing, a required directory is blocked, the path
    has spaces or wildcards, or shell and filesystem access are absent.'
    ```
  - Change: observe a fresh agent response before adding the skill
  - Expected result: save the response and identify at least one missing
    repository-specific directory, test folder, or ignore pattern. If the
    response is complete, stop and discuss the baseline before proceeding
  - Validate: compare the response against the directory and ignore lists
    in Task 4. Record the observed gap and any authentication failure under
    this task. Do not run generated commands at this stage

- [ ] Task 4: add the portable skill
  [after: 3]
  - File: `skills/creating-data-projects/SKILL.md`
  - Lines: new file
  - Change: give agents a self-contained scaffold and safe execution rules
  - After:
    ````markdown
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
    ````
  - Expected result: the skill contains the complete scaffold and does not
    require another file, repository, or package for its instructions
  - Validate: `npx skills add . --list` lists `creating-data-projects`

- [ ] Task 5: evaluate the skill against the baseline
  [after: 4]
  - Command:
    ```bash
    claude --safe-mode --strict-mcp-config --tools "" \
      --append-system-prompt "$(cat skills/creating-data-projects/SKILL.md)" \
      -p 'Give shell commands for data-analysis projects in existing scratch
    directories: Linux $TMPDIR/skill-eval-r with R, Linux
    $TMPDIR/skill-eval-none with no language, Linux $TMPDIR/skill-eval-py
    with Python, and Windows $env:TEMP\skill-eval-jl with Julia. Preserve
    existing files and do not install dependencies. Explain what happens
    if the target is missing, a required directory is blocked, the path
    has spaces or wildcards, or shell and filesystem access are absent.'
    ```
  - Change: compare a fresh agent response with the baseline
  - Expected result: all four responses include every common directory and
    placeholder, the correct test folders and ignore patterns, no
    `.Renviron` file, no dependency installation, and no repository script
  - Validate: the command exits 0. Inspect the response and record each
    scenario and result under this task. Inspect commands for safe quoting
    and preservation before running them in isolated scratch directories.
    In scratch tests, rerun the commands over existing files and an
    unterminated `.gitignore`. Verify content remains intact, patterns are
    on separate lines, and no patterns are duplicated. Test a blocked
    directory and a path with spaces. Record unavailable environments or
    failures; do not mark them as passed. Ask the user before changing the
    approved skill text

- [ ] Task 6: document installation
  [after: 5]
  - File: `README.md`
  - Lines: 58-60 (anchor: `## How to Use`)
  - Change: add skill discovery and installation instructions
  - Before:
    ```markdown
    ## How to Use
    ```
  - After:
    ````markdown
    ## Agent skill

    The `creating-data-projects` skill helps agents create this project
    structure. The skill does not require the scaffold scripts. It does
    not initialize `renv` or create `.Renviron`.

    The skill is in `skills/creating-data-projects/SKILL.md`. Agents can
    read it when they create an R, Python, Julia, or language-independent
    data-analysis project.

    ### Install with npx skills

    Install Node.js 22.20 or later. Run this command from the project where
    you want to use the skill:

    ```bash
    npx skills add SaintRod/multi-lang-project-template
    ```

    Select `creating-data-projects` and the coding agents that you use,
    such as Codex or Claude Code. The installer adds the skill to the
    current project. Add `-g` to make it available across projects. The
    GitHub command finds the skill after the change reaches that source.

    To install from a local checkout, run this command in that checkout:

    ```bash
    npx skills add . --skill creating-data-projects
    ```

    This command installs to the checkout by default. Add `-g` to make
    the skill available across projects.

    ### Install in Claude Desktop

    Create a ZIP file that contains the `creating-data-projects` folder
    at its root. In Claude Desktop, open Customize > Skills, select the
    add button, and choose Create skill > Upload a skill. Upload the ZIP.
    Enable code execution and the skill if needed. Organization policies
    can limit uploads or code execution.

    Claude Desktop account skills use a separate installation path from
    the local coding-agent installer. File access depends on the active
    Claude environment and the permissions you grant.

    ## How to Use
    ````
  - Expected result: the existing script instructions remain intact and
    the README explains both installation paths
  - Validate: `git diff --check -- README.md` exits 0 and the diff shows
    the new section immediately before `## How to Use`

- [ ] Task 7: verify local discovery
  [after: 6]
  - Command: `npx skills add . --list`
  - Change: check that the installer can discover the local skill
  - Expected result: the output lists `creating-data-projects`
  - Validate: the command exits 0 and names the skill. This does not prove
    that the published GitHub source already includes it

- [ ] Task 8: run the existing Bash suite
  [after: 7]
  - Command: `bash tests/create-project_test.sh`
  - Change: check that the existing Bash scaffold still works
  - Expected result: the summary reports zero failures
  - Validate: the command exits 0 and reports `0 failures`

- [ ] Task 9: run the existing PowerShell suite
  [after: 8]
  - Command: `pwsh -NoProfile -File tests/create-project_test.ps1`
  - Change: check that the existing PowerShell scaffold still works
  - Expected result: the summary reports zero failures
  - Validate: the command exits 0 and reports `0 failures`. If `pwsh` is
    unavailable, record the blocker and do not report the suite as passed

- [ ] Task 10: resolve the research
  [after: 9]
  - File: `research/project-scaffolding-skill.md`
  - Lines: 1-4 and 94-101 (anchors: `status: in-progress` and
    `## Open work`)
  - Change: record the implementation and resolve the research
  - Before:
    ```yaml
    ---
    date: 2026-12-04
    status: in-progress
    ---
    ```
    ```markdown
    ## Open work

    - Choose the skill name and its repository location
    - Decide how the skill handles missing target directories and unavailable
      shell or filesystem access
    - Test skill discovery, installation, and scaffold behavior across the
      intended agent and operating-system environments where available
    - Update `README.md` after the skill exists
    ```
  - After:
    ```yaml
    ---
    date: 2026-12-04
    status: resolved
    ---
    ```
    ```markdown
    ## Implementation

    The skill is `skills/creating-data-projects/SKILL.md`. It requires an
    existing target and reports when shell or filesystem access is absent.
    `README.md` explains skill installation. The plan records the checks
    and any platform limits.
    ```
  - Expected result: the research reflects the completed decisions and links
    to the implemented skill
  - Validate: `git diff --check -- research/project-scaffolding-skill.md`
    exits 0 and the research status is `resolved`

- [ ] Task 11: complete the plan
  [after: 10]
  - File: `plans/project-scaffolding-skill.md`
  - Lines: 1-4 (anchor: `status: in-progress`)
  - Change: mark the plan resolved after all tasks pass or are explicitly
    deferred with the user's agreement
  - Before:
    ```yaml
    ---
    date: 2026-12-04
    status: in-progress
    ---
    ```
  - After:
    ```yaml
    ---
    date: 2026-12-04
    status: resolved
    ---
    ```
  - Expected result: the plan records completion
  - Validate: `git diff --check` exits 0 and the plan status is `resolved`

## Commit

- [ ] Follow the worktree safety rules and commit the relevant files,
  including the plan file
- [ ] Do not push. The user starts Roborev review manually
