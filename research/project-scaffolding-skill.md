---
date: 2026-12-04
status: resolved
---

# Purpose

Record the findings and decisions for a portable skill that creates the
project structure in this repository. This research does not implement
the skill or change the scaffold scripts.

# Research

## Current repository

The repository provides a language-independent structure for data analysis
projects. The Bash script targets Linux. The PowerShell script targets
Windows. Both require an existing target directory.

Both scripts create `config`, `data/input`, `data/output`, `documentation`,
`handoffs`, `notebooks`, `plans`, `research`, `scripts`, and `src`. They
also create `.gitignore`, `LICENSE`, and `README.md` if needed. They keep
existing file contents and append missing `.gitignore` entries without
duplicates.

R and Python projects use `tests`. Julia projects use `test`. If the
language is unspecified, both directories are created. Both scripts also
create `.Renviron` for R. The Linux script initializes `renv` and can
install it. The Windows script does not initialize `renv`.

The scripts add universal ignore entries and language-specific entries.
The patterns are in `create-project.sh`, `create-project.ps1`, and
`research/gitignore-defaults.md`. The ignore entries include `.Renviron`
for R, even though the new skill will not create that file.

The repository has tests for both scripts. The README says the PowerShell
suite runs on Linux in CI and does not cover Windows-specific behavior.

## Distribution findings

The [Agent Skills specification](https://agentskills.io/specification)
defines a skill as a directory with a `SKILL.md` file. Its required YAML
fields are `name` and `description`. The name must match the directory.
The user wants a skill useful with OpenAI standards and Claude Desktop
and Code.

The [`npx skills` documentation](https://github.com/vercel-labs/skills)
lists Codex and Claude Code as supported agents. The installer searches
`skills/<name>/SKILL.md` and other documented locations. It installs to
the current project by default and supports global installation.

Claude Desktop and Cowork use skills enabled in a Claude account. The
[Claude help page](https://support.claude.com/en/articles/12512180) says
users can upload a ZIP containing the skill folder through Customize >
Skills. This is separate from installing a local coding-agent skill.

No installation or behavior test has been run for these platforms. Skill
availability and file access depend on the agent environment and user
permissions.

## Discussion and decisions

The user chose a self-contained skill over one that requires this
repository's scripts. The skill will guide agents to use shell commands
to create the structure. It must not depend on a repository checkout or
copies of the scaffold scripts.

Using the repository scripts would reuse their tests, but would require a
checkout and a compatible shell. Bundling copies would make the skill
portable, but would introduce duplicate scripts that can drift. The
self-contained instructions also require maintenance when defaults change.

The skill will focus on directories and the common placeholder files.
It will preserve existing files and retain the current universal and
language-specific `.gitignore` entries. It will select the test directory
from the language, or create both when the language is undecided.

The skill will not create language-specific artifacts. In particular, it
will not create `.Renviron`, initialize `renv`, or install dependencies.
This is an intentional difference from the current scripts.

The skill will give Windows and Linux guidance. Agents on macOS can adapt
the Linux guidance. macOS support is not a tested platform guarantee.

The README update will tell agents and users about the skill. It will
include `npx skills add` installation and the separate Claude Desktop
installation path. Use simple English for prose, but retain tables when
they help communicate the information.

The self-contained approach avoids an external script dependency, but
the skill can drift from the scripts as either changes. Future work must
compare its scaffold and ignore entries with the repository defaults.

## Validation decisions

Test the skill's generated commands in scratch directories. Test R, Python,
Julia, and an undecided language once across the available platforms.
Check directories, placeholder files, and ignore entries for each choice.
Make sure that R does not create `.Renviron`.

On each available platform, use one language for the safety cases. Check
that commands preserve existing content, handle blocked and missing paths,
and do not add duplicate ignore entries on a second run. Test paths with
spaces and literal wildcard characters. On Windows, use a legal name such
as `project[ab]`, not one containing `*` or `?`.

Test discovery when Claude Code and authentication are available. Record
unavailable checks without reporting them as passed. A separate baseline
agent run is not required.

The existing script tests do not test the new skill. Run the Bash suite
when Bash is available. Run the PowerShell suite when PowerShell 7 is
available. If `pwsh` is unavailable, record that limit and rely on the
existing CI job when it runs. Do not download tools or build a test
wrapper for Windows PowerShell 5.1. Report Git Bash on Windows as Windows,
not Linux. Do not claim a platform passed without testing it.

## Implementation

The skill is `skills/creating-data-projects/SKILL.md`. It requires an
existing target and reports when shell or filesystem access is absent.
`README.md` explains skill installation. The plan records the checks
and any platform limits.

- Untested: Linux and macOS platform behavior
- Untested: the PowerShell 7 test suite because `pwsh` is unavailable
