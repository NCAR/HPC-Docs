# Using Agentic Coding Assistants

Agentic coding assistants, including tools such as Claude Code, OpenAI Codex,
Gemini CLI, and GitHub Copilot, can read and edit files, run shell
commands, install software, and submit jobs on your behalf. The
practices below help you use these tools on shared NSF NCAR systems
without disrupting other users.

## Configure command approvals and execution limits { #require-approval-before-the-assistant-runs-commands }

Many agentic coding assistants offer automatic approval modes. Some can
run commands you pre-approve, while others can review requests on your
behalf. Commands on NSF NCAR systems run under your user account. You are
responsible for what the assistant runs and how it affects shared resources
and your allocation, as if you had entered the commands yourself.

If you are uncomfortable with the assistant running commands you have not
reviewed, turn off automatic approval and configure your tool to ask before
running shell commands. Check which actions your settings cover, since
approval modes vary by tool.

If you enable automatic approval, verify what the agent can access and
execute on the system where it will run. Start with a small project and use
available filesystem and network controls to limit access to the paths and
services the task needs. Consider requiring explicit approval for actions
with broader effects, such as large job submissions, recursive deletions,
permission changes, or writes to shared directories.

Project instructions and site-specific skills help the assistant choose
appropriate actions. Configure execution limits in the assistant's settings
or runtime. See the
[Claude Code permissions guide](https://code.claude.com/docs/en/permissions)
or the
[Codex approvals and security guide](https://learn.chatgpt.com/docs/agent-approvals-security)
for how these controls work in each tool.

## Schedule heavy commands rather than running them on a login node

Light use of an assistant on a login node is fine. Use cases such as editing files,
inspecting code, small serial scripts, and short builds are all
appropriate, just as they are for any login-node work. The problem is
that assistants readily reach for heavier operations: long compilations,
test suites, data downloads, and analysis or model runs. These are the
memory and CPU intensive processes that should run on a batch node, not
a login node (see
[Use login nodes only for their intended purposes](./shared-resources.md#use-login-nodes-only-for-their-intended-purposes)).

Instruct the assistant to schedule heavy commands instead of running
them directly. The NCAR-provided `qcmd` command is well suited to this:
it submits a single command as a batch job and waits for it to finish,
so an assistant can use it to schedule an expensive step. Use `qcmd`
for individual workload commands. For an interactive assistant session
on a compute node, use `qinteractive`.

```bash
# Run a heavy build on a batch node instead of the login node
qcmd -A <PROJECT> -- make -j 4
```

By default `qcmd` requests a shared node and 32 cores on the `develop` queue and waits for
completion; supply your project code with `-A` or the `PBS_ACCOUNT`
environment variable. See
[Submitting your first job](../pbs/index.md#submitting-your-first-job)
and the [example instructions file](#example-instructions-file) below.

## Protect shared file spaces and permissions

An assistant creates, edits, moves, and deletes files. Make sure it does
so in the right place and with the right permissions:

- Confine the assistant to a project directory rather than pointing it
   at your whole `/glade/u/home` space or a space you share with
   colleagues.
- Have it use [GLADE scratch](../storage-systems/glade/index.md) for
   temporary and intermediate files, and reserve `work` and project
   spaces for durable output, following best practices such as
   [using the most appropriate storage system](./managing-files.md#use-the-most-appropriate-storage-system).
- Set [file and directory permissions](../storage-systems/glade/setting-file-directory-permissions.md)
   when files are created, and watch for an assistant loosening
   permissions (for example, `chmod 777`) to "make something work."
- Watch for assistants generating tens of thousands of files; the
   [2,000–3,000 files per directory](./managing-files.md#configure-jobs-to-avoid-massive-directories)
   guidance applies to agent-generated output too.

## Don't let the assistant search or traverse from high-level paths

To orient itself, an assistant will often search the file tree using commands like
`find`, `grep -r`, `ripgrep`, `du`, `ls -R`, `tree`, and similar. On
GLADE these commands query shared metadata servers, and a recursive walk
of a large tree creates a metadata "storm" that slows the file system for
everyone. The same command that is trivial on a laptop can be
disruptive here.

Instruct the assistant never to traverse or search at or above shared
roots such as `/glade`, `/glade/u/home`, `/glade/work`, or
`/glade/derecho/scratch`. It should only walk inside a specific
directory you own, for example `/glade/derecho/scratch/$USER/...` and
always bound the search with a depth limit (`-maxdepth`) and an exact
subpath rather than a broad wildcard.

Where a search is unavoidable inside your own Lustre scratch space,
`lfs find` queries Lustre metadata more efficiently than plain `find`.
On GPFS spaces (`home`, `work`, `campaign`) use a tightly scoped
`find` instead. The example configuration file below spells these rules out.

## Mind your allocation

Because an assistant can submit jobs and start processes, it can charge
core-hours and consume storage without you noticing. Before authorizing
an individual job or a recurring workflow, review the command or script,
project code, queue, and resource limits. For recurring submissions, also
set limits on the number of jobs and their total allocation use. Check
your usage afterward. See
[Managing allocations](./managing-allocations.md).

Before letting an assistant drive a large experiment, contact the
[NSF NCAR Research Computing help desk](https://rchelp.ucar.edu/) as you
would for any large run.

## Keep credentials and sensitive data out of reach

Assistants read files in their working directory and may transmit that
content to a cloud model. Do not run an assistant in a directory that
contains SSH private keys, API tokens, passwords, or restricted or
embargoed data. Store secrets outside tracked files and pass only the
credentials needed for the task. Commands started by the assistant can
inherit environment variables, so keep unrelated credentials out of
its environment as well as its working files.

## Give the assistant context with instruction files

Most assistants look for Markdown instruction files in your codebase
and in a directory at the top of your user `$HOME` directory. These are
loaded automatically before doing any work. `AGENTS.md` is an open,
cross-tool convention read by Codex, Gemini CLI, GitHub Copilot, Cursor,
and many others; Claude Code reads `CLAUDE.md` (and can also import
`AGENTS.md`). Having these files well-specified and organized is the
most reliable way to make an assistant follow the practices above.
Be sure to keep them short and specific!

### Where should I put these instruction files?

As mentioned above, there
are two places that your coding assistant will look for these instruction
files. You can have instruction files in both places, but their contents
should differ.

Your **global** instruction files will be in a directory at the root of your
`$HOME` (a.k.a. `~`). Exactly where depends on which assistant you're using. For example:

| Assistant | User-level instruction file |
| --- | --- |
| Codex | `~/.codex/AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| Copilot CLI | `~/.copilot/copilot-instructions.md` |

Your global instruction files should contain guidelines that will be applicable in any
coding assistant session on the machine you're working on, regardless of
what you're actually doing. For example, for your global instruction files on
Derecho/Casper (Glade), you should include the guidelines in the example
below for working on a shared filesystem with shared login nodes. You may
also consider adding personal preferences, such as how you'd like the
coding assistant to refer to you.

**Codebase-specific** instruction files should contain guidelines relevant to
the specific codebase you're working in. These should be placed at the top
level of the codebase. (Note that, if you're collaborating with others on
a project via git, you should avoid overwriting a pre-existing instruction
file already in the repository.) Contents of a codebase-specific instruction file
should apply to all work in that codebase, not any specific project within
the codebase.

### Example instructions file

The example below is a starting point you can copy into a global instruction
file and adapt to your work, including which actions you want to review.

!!! tip
    To support multiple tools from a single source, keep the content in (e.g.)
    `AGENTS.md` and make `CLAUDE.md` a symlink to it, or have `CLAUDE.md`
    contain a single line importing it using the syntax `@path/to/AGENTS.md`.
    With the latter method, you can add any Claude-specific instructions below
    the line with `@...`.
    If you have separate instructions in `AGENTS.md` and `CLAUDE.md`, Claude
    is likely to *only* read the latter.

```markdown
# Working on NSF NCAR HPC shared systems

This assistant runs on **shared login nodes** (Derecho/Casper) and operates on
**GLADE**, a multi-petabyte shared parallel filesystem. Commands that are cheap on a
laptop can degrade the system for every other user here. Follow these rules in
addition to anything I ask.

## Filesystem traversal — never recurse/search from high-level paths

GLADE metadata servers are shared. A recursive walk or search of a large tree (find,
lfs find, du, ls -R, tree, grep -r, ripgrep/rg, wc -l over many files) hammers the
metadata servers and slows the filesystem for every user.

- NEVER run `find`, `lfs find`, `du`, `ls -R`, `tree`, `grep -r`, `rg`, or any
  recursive / globbing traversal or search at or above these levels:
  `/`, `/glade`, `/glade/u`, `/glade/u/home`, `/glade/work`, `/glade/campaign`,
  `/glade/derecho`, `/glade/derecho/scratch`, or any other shared root.
- Only traverse inside a specific user or project subdirectory you own or were pointed
  at — e.g. `/glade/derecho/scratch/$USER/...`, `/glade/work/$USER/...`,
  `/glade/u/home/$USER/...`. Never one level up from there.
- Always bound traversals: add `-maxdepth`, target an exact subpath, and avoid wildcard
  globs that expand to thousands of entries.
- Prefer locating files via a known path or a project index over searching the tree.

## Match the tool to the filesystem type

GLADE is a mix of filesystem technologies, and the right traversal tool differs:

- **Lustre** — `/glade/derecho/scratch` is Lustre. When you must search within your own
  scratch subdirectory, prefer `lfs find` over plain `find`: it queries Lustre metadata
  more efficiently and avoids per-file stat storms on the MDS. Still scope it to
  `/glade/derecho/scratch/$USER/...` and bound the depth.
- **GPFS** — `/glade/u/home`, `/glade/work`, and `/glade/campaign` are GPFS. `lfs`
  commands do not apply here. Use a tightly scoped `find` with `-maxdepth` against an
  exact subpath, never a broad GPFS tree.

## Compute — schedule heavy work, don't run it on a login node

Light use of a login node is fine: editing, inspecting code, small serial scripts,
and short builds. Heavy work should be scheduled on a batch node.

- Do NOT run CPU/GPU/memory-intensive work directly on a login node: long
  compilations, test suites, large data processing/downloads, model inference, or
  model runs.
- Schedule a single heavy command with `qcmd`, which submits it as a batch job and
  waits for completion: `qcmd -A <PROJECT> -- <command>` (e.g.
  `qcmd -A <PROJECT> -- make -j 4`). For multi-step or interactive work, use a
  `qinteractive` session or a `qsub` job script.
- Before submitting through `qcmd`, `qinteractive`, or `qsub`, check the
  command, project/account code `<PROJECT>`, queue, and resource request
  against the limits I have approved for this task. Ask me before submitting
  a job outside those limits or when no limits have been agreed.
- Cap build parallelism — never `make -j` unbounded; use a small fixed `-j` (e.g. 2–4).
- Don't load large files wholly into memory (`cat`/reading multi-GB files). Use
  `head`/`tail`/streaming, and read only the byte ranges you need.

## Processes & I/O

- Don't spawn many parallel processes or long-running background jobs. Prefer one
  foreground command at a time; clean up anything you background.
- Avoid tight polling loops (`tail -f`, repeated `ls`/`stat` in a loop).
- Write large or numerous outputs to scratch/work, never to `$HOME` (small, backed-up
  quota). Avoid creating huge numbers of tiny files — it's expensive on a parallel FS
  (keep under ~2,000–3,000 per directory).
- Use relative paths and `$USER`; never hardcode usernames or absolute home paths.

## Files, permissions, and secrets

- Set sensible permissions on new files; never use `chmod 777`. Ask before deleting
  files, changing permissions, or running anything recursive (`rm -rf`, `chmod -R`).
- Keep SSH keys, API tokens, passwords, and restricted or embargoed data
  outside this session. Ask me before accessing or passing credentials to
  another process.

## Software environment

- Software is provided through Lmod. Use `module load <name>`; do not install system
  packages. Use a conda/virtualenv or `pip install --user` for Python packages.

## Code conventions (fill in for your project)

- <language/framework and versions, e.g. Fortran 2008, NetCDF-Fortran>
- Build command: <e.g. the job script that wraps `make`>
- Test command: <e.g. the qsub script that runs the test suite>
- <Any style rules that differ from defaults>

## When unsure

If a command might touch a large tree or use significant CPU/memory, stop and scope it
down (narrower path, depth limit, batch job) or ask before running it.
```
