# CLAUDE.md

Guidance for Claude Code (claude.ai/code) and other AI assistants working in this repository.

## Current state of this repository

**This repository is empty.** As of the latest commit it contains exactly one
tracked file — an empty `.gitkeep` placeholder — and nothing else:

```
.
├── .gitkeep       # placeholder so the empty repo can be committed
└── CLAUDE.md      # this file
```

There is no source code, no build system, no dependency manifest, no test
suite, no CI configuration, and no application entry point. Verified against
every branch (`main` and `claude/claude-md-docs-vkabfe`) and the full commit
history (a single commit, `Initialize repository`).

**Do not assume otherwise.** If you were handed a task that references
existing modules, tests, or build commands in this repo, that context is stale
or belongs to a different repository — stop and confirm with the user rather
than inventing a structure to match.

## Working in an empty repository

Before answering questions about "the codebase" or running any command,
confirm what actually exists:

```bash
git ls-files                    # authoritative list of tracked files
git log --oneline --all         # full history across branches
ls -la                          # includes untracked/ignored files
```

When the first real code lands, whoever adds it (human or assistant) should
replace the placeholder sections below with the real thing. A CLAUDE.md that
describes a structure the repo doesn't have is worse than no CLAUDE.md.

## Repository

- **Remote:** `https://github.com/aishwaryar30/skill`
- **Default branch:** `main`
- **Name:** `skill` — the intended purpose is not yet documented anywhere in
  the repo. Do not infer it. Ask the user what this repository is for before
  scaffolding anything into it.

## Git workflow

These conventions are in force for assistant-driven work and are the only
established conventions this repository currently has:

- **Never commit directly to `main`.** Work on a feature branch; for
  assistant sessions the branch is assigned in the task setup (e.g.
  `claude/claude-md-docs-vkabfe`). Create it locally if it does not exist.
- **Push with upstream tracking:** `git push -u origin <branch-name>`.
- **Retry pushes on network failure only**, up to 4 times with exponential
  backoff (2s, 4s, 8s, 16s). Do not retry on rejected/non-fast-forward pushes
  — re-fetch and reconcile instead.
- **Fetch narrowly:** `git fetch origin <branch-name>` rather than fetching
  everything.
- **Do not open a pull request unless the user explicitly asks for one.**
- **Never force-push a branch someone else may have checked out.** On a branch
  you created yourself, follow the user's stated preference.
- If the PR for a working branch has already merged, do not stack new commits
  on the merged history — restart the branch from the latest `main`
  (`git fetch origin main && git checkout -B <branch> origin/main`) and push
  the follow-up work as a new change.

## Commit messages

No convention is established yet (the single existing commit,
`Initialize repository`, is a bare imperative subject line). Until the user
specifies otherwise:

- Imperative mood, concise subject line (`Add X`, not `Added X` / `Adds X`).
- Body paragraph only when the *why* isn't obvious from the diff.
- Do not include model identifiers, session URLs, or assistant branding in
  commit messages, code comments, or any other artifact pushed to the repo.

## Build, test, and lint — not yet defined

There are no commands to run. There is no package manager, task runner, or
test framework configured.

When tooling is introduced, document here:

- the exact install command,
- the build command,
- how to run the full test suite **and a single test** (the single-test
  invocation matters most — assistants iterate on one failing test),
- the lint/format/typecheck commands a contributor runs before pushing.

Until then: do not guess at commands, and do not report a build or test as
passing when nothing was run.

## Architecture — not yet defined

Nothing to describe. When code lands, this section should cover the parts that
are *not* discoverable by reading a single file: how the major pieces fit
together, the data or request flow across module boundaries, and any
non-obvious constraint a change has to respect. Skip anything a reader gets
for free from `git ls-files` or a directory listing.

## Conventions for maintaining this file

- Keep it grounded in what is actually in the tree. Verify claims against the
  files before writing them down.
- Prefer specifics that save a future session real time (exact commands,
  gotchas, cross-cutting invariants) over generic advice.
- Delete sections that stop being true. Stale guidance gets followed.
