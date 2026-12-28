---
name: codex-collab
description: >-
  Invoke the local OpenAI Codex CLI (`codex`) from Antigravity sessions, subagents, or
  `/swarm` workers for cross-model code review, architecture/design second opinions,
  tricky bug triage, or isolated subtask implementation. Use when the user asks to
  consult Codex, have Codex review changes, get a second opinion from Codex, delegate
  a subtask to Codex, or when a Swarm coordinator/verifier/worker needs independent
  cross-model verification.
---

# Codex Collaboration (`codex-collab`)

Delegate focused review, reasoning, or isolated coding subtasks to the local OpenAI Codex CLI (`codex`) without persisting Codex session files to `~/.codex/` or cluttering the Codex Desktop App sidebar by default.

## CLI Discovery & Version Compatibility

- **Default binary**: Invoke `codex` from `PATH` (macOS, Linux, Windows).
- **If `codex` is missing, rejects flags, or returns `model_not_in_accessible_catalog`**:
  - Check `codex --help`, `codex exec --help`, and `codex exec review --help` to confirm supported flags for the installed version.
  - Note that `model_not_in_accessible_catalog` can stem from an outdated CLI, account permissions, or `~/.codex/config.toml` model settings. Suggest upgrading `codex` (e.g., `brew upgrade --cask codex` or `npm i -g @openai/codex@latest`), or checking `~/.codex/config.toml`.
  - On macOS, if the ChatGPT/Codex Desktop App is installed, you may fall back to its bundled binary if present:
    `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`
- **Safe flag degradation**: If an older `codex` version rejects optional flags such as `--effort`, omit only that optional flag. **Never** silently drop safety flags (`--ephemeral` or `-s read-only`).

## Core Guardrails

1. **Ephemeral by default**: Run `codex --no-daemon exec --ephemeral ...` so Codex does not persist session files to disk or surface temporary threads in the Codex Desktop App sidebar. (Note: `--ephemeral` only controls Codex session persistence — prompts and referenced code are still sent to OpenAI's API through the local CLI, and host tool logs or terminal output may remain.)
2. **Data hygiene**: Do not include credentials, API keys, tokens, or unrelated private files in prompts sent to Codex unless explicitly authorized by the user.
3. **Read-only by default**: Use `-s read-only` unless the user (or Swarm coordinator brief) explicitly asks Codex to edit code.
4. **Recursion guard (prompt-based modes A / C / D)**: Always prepend this exact tag at the top of every prompt sent to Codex:
   `[Subagent mode: You are being consulted by Antigravity. Complete this task directly. Do NOT invoke agy, delegate back to Antigravity, or spawn recursive codex calls.]`
   *(Note: native `codex exec review` with `--uncommitted`, `--base`, or `--commit` rejects custom `[PROMPT]` arguments, so use Mode A when custom review instructions or explicit recursion-guard wording are required.)*
5. **Safe prompt passing (no shell interpolation)**: Pass **all** dynamic prompts (including short ones) via `stdin` from a prompt file — never interpolate untrusted code, logs, or user text inside double-quoted shell strings. Always double-quote path, branch, commit SHA, and model variables.
6. **Private temporary directories & exact cleanup**:
   - **macOS / Linux**: Create a private directory using `umask 077` and `mktemp -d`.
   - **Windows PowerShell**: Create a random subdirectory under `$env:TEMP` with restricted access (or capture stdout directly when no file handoff is needed).
   - Delete **only** the exact temporary directory/files created by this invocation — including on failure, cancellation, or timeout. **Never** run wildcard cleanup such as `rm /tmp/codex-*.md`.
7. **Flag placement**:
   - `--no-daemon` is a top-level `codex` flag and must come **before** `exec`.
   - `--ephemeral`, `-s`, `-C`, `--skip-git-repo-check`, `-m`, `--effort`, and `-o` come **after** `exec` (and **before** `review` or `resume`; `-C` and `-s` cannot be placed after `review` or `resume`).
   - `--worktree` **cannot** be combined with `--ephemeral` — see Mode C.
8. **Scoped approvals & sandbox handling**: `codex` needs `~/.codex` config/auth and outbound network access. Try sandboxed first unless already known blocked in this session; only request `BypassSandbox: true` after confirming a sandbox permission or network failure, stating the exact command and reason. Use one-time or per-session approval (or narrow read-only rules) — do **not** recommend permanently auto-approving the entire `codex` prefix.
9. **Non-Git workspaces**: Add `--skip-git-repo-check` when running `codex exec` outside a Git repository. `codex exec review` requires a Git repo; outside one, fall back to Mode A with `-s read-only --skip-git-repo-check`.
10. **Async & failure closure**: Codex runs commonly take 15–120+ seconds. Run with `WaitMsBeforeAsync: 10000` and `NotificationTimeoutSeconds: 180` (`300` for large reviews/edits) and wait reactively. A timeout notification does **not** mean the process exited — verify process status, exit code, and output file completeness before reading results, retrying, or releasing write access.

## Model & Reasoning Effort (`-m` / `--effort`)

- **Default model**: Omit `-m` so Codex inherits the user's own default model from `~/.codex/config.toml`. Do **not** hardcode preview or account-specific model slugs.
- **Explicit override**: Pass `-m "$model"` only when the user names a model or asks for a faster/heavier tier. Check `~/.codex/config.toml` or `~/.codex/models_cache.json` (or ask the user) to verify available models.
- **Task-based `--effort` presets** (place after `exec`, before `review`):
  - **Quick check / small diff**: `--effort low`
  - **Standard review / second opinion (default)**: omit (inherit user default) or `--effort medium` / `high`
  - **Hard bug / critical architecture review**: `--effort high` or `xhigh` (`max` only for exceptionally hard problems)
  - **Avoid in subagent / Swarm calls unless explicitly requested**:
    - `ultra`: higher-cost, higher-latency autonomous effort tier.
    - `persistent`: long-horizon autonomous mode prone to hitting command timeouts.

## Standard Operating Modes

### Mode A — Read-only Consultation / Second Opinion / Bug Triage (Default)

Write the prompt (starting with the recursion guard tag) to `"$prompt_file"` inside a private temporary directory via `write_file`.

**macOS / Linux (Bash / Zsh)**:

```bash
workspace="/path/to/workspace"
umask 077
tmp_dir=$(mktemp -d)
trap 'rm -rf "$tmp_dir"' EXIT
prompt_file="$tmp_dir/prompt.md"
output_file="$tmp_dir/output.md"
# Write prompt (starting with the recursion guard tag) to "$prompt_file" first.
codex --no-daemon exec --ephemeral -s read-only -C "$workspace" -o "$output_file" - < "$prompt_file"
```

**Windows (PowerShell)**:

```powershell
$workspace = 'C:\path\to\workspace'
$tmpDir = Join-Path $env:TEMP ("codex-collab-" + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $tmpDir -Force | Out-Null
$promptFile = Join-Path $tmpDir 'prompt.md'
$outputFile = Join-Path $tmpDir 'output.md'
$prevEncoding = $OutputEncoding
try {
  $OutputEncoding = [System.Text.UTF8Encoding]::new($false)
  # Write prompt (starting with the recursion guard tag) to $promptFile first.
  Get-Content -LiteralPath $promptFile -Raw -Encoding UTF8 |
    codex --no-daemon exec --ephemeral -s read-only -C "$workspace" -o "$outputFile" -
} finally {
  $OutputEncoding = $prevEncoding
  Remove-Item -LiteralPath $tmpDir -Recurse -Force -ErrorAction SilentlyContinue
}
```

Optional override: add `--effort high` (or `-m "$model" --effort xhigh`) right after `--ephemeral`. Outside a Git repo, add `--skip-git-repo-check` after `-s read-only`. Read `"$output_file"` (after confirming exit code `0`), verify every claim against the codebase, then ensure `"$tmp_dir"` is removed.

### Mode B — Native Cross-model Code Review (Git Repo, Ephemeral)

> **Important**: `codex exec review --uncommitted`, `--base`, and `--commit` are **mutually exclusive** with custom `[PROMPT]` arguments, so the recursion-guard prefix cannot be injected here. Use Mode A whenever custom instructions or explicit recursion-guard wording are required.

```bash
workspace="/path/to/repo"
base_branch="main"
commit_sha="HEAD"
umask 077
tmp_dir=$(mktemp -d)
trap 'rm -rf "$tmp_dir"' EXIT
output_file="$tmp_dir/review.md"

# Uncommitted changes
codex --no-daemon exec --ephemeral -s read-only -C "$workspace" -o "$output_file" review --uncommitted

# Against a base branch (replace base_branch with the repo's actual base branch)
codex --no-daemon exec --ephemeral -s read-only -C "$workspace" -o "$output_file" review --base "$base_branch"

# Specific commit
codex --no-daemon exec --ephemeral -s read-only -C "$workspace" -o "$output_file" review --commit "$commit_sha"
```

Optional override: add `--effort high` (or `-m "$model" --effort high`) before `review`. Always confirm the target worktree actually contains the changes being reviewed (see `/swarm` rules below).

### Mode C — Isolated Code Implementation (Opt-in Only)

> **Critical**: `--worktree` **cannot** be combined with `--ephemeral` (`Error: --worktree cannot be combined with --ephemeral`). Choose one of the two options below:

- **Option 1 (Recommended — stays ephemeral via external Git worktree)**: Create an isolated worktree outside Codex first, run Codex ephemerally inside it, verify changes (`git status --short`, `git diff`, `git diff --cached`, and tests), integrate, then clean up the worktree:
  ```bash
  repo="/path/to/repo"
  wt_dir="/path/to/isolated-worktree"
  branch="codex/subtask-name"
  umask 077
  tmp_dir=$(mktemp -d)
  trap 'rm -rf "$tmp_dir"' EXIT
  prompt_file="$tmp_dir/prompt.md"
  output_file="$tmp_dir/output.md"

  git -C "$repo" worktree add "$wt_dir" -b "$branch"
  codex --no-daemon exec --ephemeral -s workspace-write -C "$wt_dir" -o "$output_file" - < "$prompt_file"
  git -C "$wt_dir" status --short
  git -C "$wt_dir" diff
  git -C "$wt_dir" diff --cached
  # After review/merge:
  # git -C "$repo" worktree remove "$wt_dir"
  ```
- **Option 2 (Codex-managed `--worktree`, persists a Codex session)**: Only when the user explicitly accepts persisting a session file, omit `--ephemeral`:
  ```bash
  repo="/path/to/repo"
  umask 077
  tmp_dir=$(mktemp -d)
  trap 'rm -rf "$tmp_dir"' EXIT
  prompt_file="$tmp_dir/prompt.md"
  output_file="$tmp_dir/output.md"

  codex --no-daemon exec --worktree -s workspace-write -C "$repo" -o "$output_file" - < "$prompt_file"
  ```
- **`/swarm` worker in an isolated working copy**: Before any write call, verify isolation with `git rev-parse --show-toplevel` and `git worktree list --porcelain` so no other agent shares the same working tree. If confirmed isolated, run Option 1's `codex` command directly against `-C "$worker_pwd"` (no extra `git worktree add` needed). If isolation cannot be confirmed, fall back to `-s read-only`.

### Mode D — Persistent Multi-turn Follow-up (Opt-in Only, NOT for Parallel Swarm)

Only when the user explicitly requests a persistent multi-turn discussion. Capture the explicit session ID (`thread.started.thread_id` from `--json` output) instead of using `resume --last`, which can collide with other sessions in the same directory:

```bash
workspace="/path/to/workspace"
umask 077
tmp_dir=$(mktemp -d)
trap 'rm -rf "$tmp_dir"' EXIT
prompt_file="$tmp_dir/turn1.md"
followup_file="$tmp_dir/turn2.md"
events_file="$tmp_dir/events.jsonl"
output_file="$tmp_dir/output.md"

# Turn 1 (omit --ephemeral so the session can be resumed; keep read-only unless write is approved)
codex --no-daemon exec --json -s read-only -C "$workspace" -o "$output_file" - < "$prompt_file" > "$events_file"
# Extract thread_id from "$events_file" (event.type == "thread.started").
session_id="replace-with-thread-id"

# Follow-up (same workspace, explicit session ID, recursion guard included in followup_file)
codex --no-daemon exec -C "$workspace" -s read-only -o "$output_file" resume "$session_id" - < "$followup_file"
```

## `/swarm` Collaboration Rules

- **Role fit**:
  - **Coordinator**: Optional pre-flight Mode A (`read-only`) architecture/plan sanity check before briefing workers, and explicitly instruct `@verifier` or specialist workers in their brief to load `codex-collab` when cross-model review helps.
  - **Verifier (`@verifier`)**: Highest-leverage consumer — run Mode B (or Mode A when custom review instructions are needed) on authors' exact diffs.
  - **Author / Debugger**: Optional Mode A (`read-only`) when stuck on a hard bug, or Mode C only when explicitly assigned by the coordinator.
- **Isolation & concurrency hygiene (mandatory in Swarm)**:
  1. In Antigravity `/swarm`, `workspace:"share"` and `workspace:"branch"` create isolated working copies per worker, whereas `inherit` shares the workspace. **Still verify** the actual path before any write using `git rev-parse --show-toplevel` and `git worktree list --porcelain` — enforce a **single writer per working tree** (including Antigravity itself and Codex). Downgrade to `-s read-only` if isolation is unconfirmed.
  2. When handing work to `@verifier`, authors must report the exact **worktree path**, **base commit**, and **head commit** (or patch file). Never have `@verifier` blindly run `review --uncommitted` inside its own working copy when changes live in an author's worktree.
  3. Always pass `-C "$worker_pwd"` explicitly and create a private temp dir (`mktemp -d`) per invocation; never use wildcard cleanup or `resume --last` in parallel Swarm runs.
  4. Wait for process exit and verify exit code before reading output or retrying after a timeout notification.
  5. Keep calls targeted and post a concise, verified summary to the Swarm board instead of raw output dumps.

## Synthesis & Verification Rule

Never blindly trust Codex's output. Independently verify referenced file paths, line numbers, APIs, and proposed fixes against the actual repository before recommending or applying changes.
