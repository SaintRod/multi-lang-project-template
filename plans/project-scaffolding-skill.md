---
date: 2026-12-04
status: resolved
---

# Purpose

Create a portable skill for a data-analysis project structure and explain
how to install it. The design is in
`research/project-scaffolding-skill.md`. Use the
`superpowers:executing-plans` skill when implementing this plan.

Follow `superpowers:using-superpowers` throughout implementation. If its
content is already loaded, do not load it again. Before each response or
action, identify and invoke relevant skills. Announce each skill and its
purpose. This approved plan and `research/project-scaffolding-skill.md`
satisfy brainstorming; do not write new specs or plans. Apply process
skills before implementation skills.
Track skill checklists under the related plan tasks. Follow user and
repository instructions when they conflict with a skill.

The skill is `skills/creating-data-projects/SKILL.md`. It will give agents
the directory and ignore patterns they need without using this repository
or its scripts. The README will explain copying the skill folder,
`npx skills add`, and Claude Desktop installation. Do not assume `npx` is
installed. The existing scripts and their behavior are out of scope.

The selected behavior is to require an existing target directory, as the
current scripts do. If the target is missing, ask the user to create it or
provide another path. If shell or filesystem access is unavailable, report
the limit and provide instructions rather than claim success.

Use the Agent Skills standard fields `name` and `description`. Provide
Linux and Windows guidance. macOS agents can adapt the Linux guidance, but
macOS is not a tested platform guarantee. Do not initialize `renv`, create
`.Renviron`, or install language dependencies.

Risks: the standalone skill can drift from the scripts, and agent output
can vary. Test generated commands in scratch directories. Do not claim a
platform passed if its environment or authentication is unavailable.
Do not download tools. Git Bash on Windows is not a Linux environment.
The user accepts recording unavailable discovery and platform checks as
untested. A failed available check is not a passed or deferred check.

The status edits below show the front matter as it exists on the plan
date. If execution occurs on a later date, also add or update `updated`
with that date as required by the repository instructions.

# Tasks

- [x] Task 1: start the plan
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

- [x] Task 2: start the research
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

- [x] Task 3: identify available validation tools
  [after: 2]
  - Command:
    ```bash
    bash -c 'uname -s; for tool in claude pwsh; do
      if command -v "$tool"; then :; else printf "%s unavailable\n" "$tool"; fi
    done'
    ```
  - Change: identify the environment and available validation tools
  - Expected result: the command reports the platform and each tool path
    or an unavailable message
  - Validate: the command exits 0 and prints a result for each tool. Record
    the platform and unavailable tools under this task
  - Result: Windows Git Bash (`MINGW64_NT-10.0-26200`), Claude Code
    available, PowerShell 7 (`pwsh`) unavailable. Windows PowerShell is
    available for direct scaffold checks

- [x] Task 4: add the portable skill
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
  - Validate: Task 5 covers discovery and behavior
  - Result: added the approved skill text without changes

- [x] Task 5: install and evaluate the skill
  [after: 4]
  - Command:
    ```bash
    eval_dir="$(mktemp -d)"
    mkdir -p "$eval_dir/.claude/skills"
    cp -R skills/creating-data-projects "$eval_dir/.claude/skills/"
    (cd "$eval_dir" && claude --setting-sources project \
      --strict-mcp-config --tools "Skill" \
      --output-format stream-json --verbose \
      -p 'Give shell commands for data-analysis projects in existing scratch
    directories: Linux $TMPDIR/skill-eval-r with R, Linux
    $TMPDIR/skill-eval-none with no language, Linux $TMPDIR/skill-eval-py
    with Python, and Windows $env:TEMP\skill-eval-jl with Julia. Preserve
    existing files and do not install dependencies. Explain what happens
    if the target is missing, a required directory is blocked, the path
    has spaces or wildcards, or shell and filesystem access are absent.')
    ```
  - Change: install the skill by copying it and test discovery and behavior
  - Expected result: the agent loads `creating-data-projects` from its
    description. Its commands create the specified structure and ignore
    entries without installing dependencies or using repository scripts
  - Validate: if Claude Code and authentication are available, run the
    command. Record its exit status and the matching `Skill` tool call and
    successful tool result. If the tool result is missing or marked as an
    error, discovery failed. If the `init` event lists user-level skills
    or plugins, record that discovery is not isolated. If Claude Code or
    authentication is unavailable, record discovery as untested

    Run the generated commands in scratch directories. Adapt the language
    and target for each case. If discovery is untested, follow the skill to
    produce commands locally. Record that this is not an independent agent
    evaluation. Cover R, Python, Julia,
    and an undecided language once across the available platforms. For each
    choice, check the directories, placeholders, and complete ignore
    patterns against Task 4. Confirm that R does not create `.Renviron`.

    On each available platform, use one language for the safety cases.
    For a path with spaces and an unterminated `.gitignore`, run twice.
    Confirm that existing content remains intact and no pattern is
    duplicated. Check a literal wildcard path, a missing target, and a
    required directory blocked by a file. On Windows, use a legal name such
    as `project[ab]`, not one containing `*` or `?`. Confirm that failure
    does not claim success or remove content. When agent discovery is
    available, check that its response gives instructions instead of
    claiming success when shell and filesystem access are unavailable.
    Record results and unavailable environments under this task. Report
    Git Bash on Windows as Windows, not Linux. Ask the user before changing
    the approved skill text
  - Result: Claude Code exited 0 and called `Skill` with
    `creating-data-projects`; the matching tool result reported success.
    Built-in plugins were listed, so discovery was not isolated
  - Result: generated Windows PowerShell commands, adapted for each language
    and target, passed R, Python, Julia, and undecided scaffold and ignore
    checks. R did not create `.Renviron`
  - Result: Windows Julia commands preserved existing files and an
    unterminated ignore file across two runs, handled spaces and literal
    brackets, and failed without removing content for missing and blocked
    paths. The agent provided instructions without claiming execution
  - Untested: Linux and macOS platform behavior. Git Bash is Windows

- [x] Task 6: document installation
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

    ### Install by copying

    Copy the `skills/creating-data-projects` folder into your agent's
    skills directory. For Claude Code, use `.claude/skills/` in a project
    or `~/.claude/skills/` for all projects. This needs no extra tools.

    ### Install with npx skills

    If you have Node.js 22.20 or later, you can use the `skills` installer
    instead. Run this command from the project where you want the skill:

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
    the README explains all three installation paths
  - Validate: `git diff --check -- README.md` exits 0 and the diff shows
    the new section immediately before `## How to Use`
  - Result: the diff check passed and the installation section precedes
    `## How to Use`

- [x] Task 7: run the existing Bash suite
  [after: 6]
  - Command: `bash tests/create-project_test.sh`
  - Change: check that the existing Bash scaffold still works
  - Expected result: the summary reports zero failures
  - Validate: the command exits 0 and reports `0 failures`. If Bash is
    unavailable, record the check as untested
  - Result: Windows Git Bash reported 84 checks and 0 failures

- [x] Task 8: run the existing PowerShell suite
  [after: 7]
  - Command: `pwsh -NoProfile -File tests/create-project_test.ps1`
  - Change: check that the existing PowerShell scaffold still works
  - Expected result: the summary reports zero failures
  - Validate: the command exits 0 and reports `0 failures`. If `pwsh` is
    unavailable, record the check as untested and rely on the existing CI
    job when it runs. Do not download tools or create a PowerShell 5.1
    test wrapper. Do not report the suite as passed without its result
  - Untested: PowerShell 7 (`pwsh`) is unavailable. The existing CI job
    can run this suite

- [x] Task 9: resolve the research
  [after: 8]
  - File: `research/project-scaffolding-skill.md`
  - Lines: 1-4 and 118-125 (anchors: `status: in-progress` and
    `## Open work`)
  - Change: record the implementation and resolve the research unless an
    available check failed. Unavailable checks count as deferred under the
    Purpose's acceptance; append each to the Implementation section as an
    `Untested:` bullet. If an available check failed, keep
    `status: in-progress` and record the failure under the failed task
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
    exits 0, each unavailable check has an `Untested:` bullet, and the
    status is `resolved`, or `in-progress` when an available check failed
  - Result: the diff check passed and unavailable platform and PowerShell 7
    checks are recorded in the research

- [x] Task 10: complete the plan
  [after: 9]
  - File: `plans/project-scaffolding-skill.md`
  - Lines: 1-4 (anchor: `status: in-progress`)
  - Change: mark the plan resolved unless an available check failed;
    untested checks count as deferred under the Purpose's acceptance. If
    an available check failed, keep `status: in-progress`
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
  - Validate: `git diff --check` exits 0 and the plan status is
    `resolved`, or `in-progress` when an available check failed
  - Result: the plan is resolved and unavailable checks are recorded above

## Commit

- [x] Follow the worktree safety rules and commit the relevant files,
  including the plan file
- [ ] Do not push. The user starts Roborev review manually
