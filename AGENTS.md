# Workspace instructions

- Use the [repository map](README.md#repository-map) to identify the project
  that owns the requested change.
- If a checkout is missing, clone only the repositories needed for the current
  task when possible. Use the URL and destination from `mise.toml` or
  `mise.extras.toml` and run `git clone <url> <destination>` from the workspace
  root. Use `mise run clone` when the task requires the full default set.
  Clone optional repositories only when the user explicitly requests them.
- When working in a cloned repository under `repos/`, read its `AGENTS.md`
  and any applicable nested `AGENTS.md` before starting. Before editing,
  also read its README and applicable contributor instructions.
- If a repository under `repos/` is on a branch other than its main branch
  (`main` or `master`), ask the user before making changes whether to switch
  to the main branch and update it or commit on the current branch. If the user
  asks for a new branch, ask whether to create it from the updated main branch
  or from the current branch.
- Never push directly to a repository's main branch (`main` or `master`) without
  explicit user confirmation right before pushing (even if a skill or earlier
  instruction mentions pushing to `main`). Always state which repository, branch,
  and commit(s) will be pushed and wait for the user's confirmation.
- Make changes and run the documented checks from the owning repository.
  For cross-repository work, verify each affected project and report the results.
- When running `git` or other tools that support `-C <path>` against a nested
  repository under `repos/`, pass `-C repos/<repo>` (for example,
  `git -C repos/<repo> push`) instead of chaining `cd repos/<repo> && ...`.
- When adding or updating repositories in the metarepo, keep `README.md`,
  `mise.toml` / `mise.extras.toml`, and `ai-metarepo.code-workspace` in sync.
- When asking the user to choose among alternatives, prefer interactive choice
  buttons (for example, via `ask_question`) whenever possible.
- Whenever practical, after completing a stage of work, show the user concrete,
  visible results of running the code (for example, sample filtered or kept
  strings, newly translated or patched strings, or before/after counts) rather
  than only describing the code changes.

## Translation backups and generated files

- Do not edit translation files in `repos/translations-backup`. The next sync
  from Transifex will overwrite manual edits.
- Do not manually edit generated files in automated repositories such as
  `repos/autobuild` and `repos/update-data`. You may save or commit the output
  after regenerating it with the scripts from the repository that owns it.

## Local game installations

- Read `game-installations.local.toml` for local game directories. Each
  `[[installation]]` has a `channel` and an absolute `path`. Fixed builds may
  also have `platform` and `version`. Keep this machine-specific file ignored.
- A Steam directory can change platform or version. Determine both from the
  installed executable before testing. If using a `.bak`, also verify that its
  build matches the installed game.

## Code review and pull requests

- For repositories under `repos/`, always run local formatting, tests, linters,
  and builds first, then run a local `--fresh` CodeRabbit review via the
  `code-review` skill **before every push** (both before the initial push /
  opening a PR and before pushing updates to an existing PR). Local CodeRabbit
  reviews are also rate-limited, so do not run them after every individual
  change or intermediate commit while still iterating—wait until all planned
  changes/refactorings are complete and the user confirms it is time to review,
  push, or open/update a PR, then run the local review once right before
  pushing (unless the user explicitly asks for an earlier review). Do not run
  CodeRabbit review on the metarepository (`ai-metarepo`) itself or on pure
  version-bump commits (e.g. bumping `Cargo.toml`/`Cargo.lock` or `build.zig.zon`
  for a release). Never push unreviewed commits in those repositories:
  only push once the local review on the exact commits to be pushed reports no
  actionable `critical`, `major`, or `minor` issues. If the local review rate
  limit is exhausted, stop and ask the user how to proceed before pushing.
  GitHub PR CodeRabbit reviews have a strict hourly rate limit and long
  cooldown, so catching everything locally first avoids wasting PR review quota.
- For branch review before pushing, run `coderabbit review --agent --fresh
  --base <main-branch> --committed --dir <repo>` (use `--uncommitted` for
  unstaged/staged local edits). Always pass `--fresh` after making fixes,
  run with sufficient timeout (600+ seconds), and wait for completion rather
  than interrupting on heartbeats.
- Triage findings carefully: fix real `critical`, `major`, and `minor` defects,
  verify `Question` items against the code rather than adding unnecessary
  complexity, and re-run `--fresh` local review after fixes until no actionable
  defects remain (avoiding unnecessary churn beyond 1–2 fix passes).
- When inspecting GitHub PR feedback, check both inline review comments and
  `Additional comments` in the review body. If the PR reviewer is rate-limited,
  batch all fixes, verify them with local tests and local `code-review`, and
  push once instead of pushing small incremental commits.
- In PR titles and descriptions, explain **why** the changes are needed and what
  user-visible problem or goal they address (for example, fixing a crash when
  saving a world), not only the low-level implementation details.
