---
name: grok-collab
description: >-
  Invoke the local xAI Grok Build CLI (`grok`) from Antigravity sessions, subagents, or
  `/swarm` workers for cross-model code review, architecture/design second opinions,
  tricky bug triage, or isolated subtask implementation. Use when the user asks to
  consult Grok, have Grok review changes, get a second opinion from Grok, delegate
  a subtask to Grok, run a tri-model check (Antigravity + Codex + Grok), or when a
  Swarm coordinator/verifier/worker needs independent cross-model verification.
---

# Grok Build Collaboration (`grok-collab`)

Delegate focused review, reasoning, or isolated coding subtasks to the local xAI Grok Build CLI (`grok`) while keeping `~/.grok` session history clean by deleting one-shot sessions immediately after completion.

## CLI Discovery & Version Compatibility

- **Default binary**: Invoke `grok` from `PATH` (macOS, Linux, Windows).
- **If `grok` is not yet on `PATH` (fresh install before restarting shell)**:
  - **macOS / Linux**: Check `~/.local/bin/grok` (or `~/.grok/bin/grok`).
  - **Windows**: Check `$env:USERPROFILE\.grok\bin\grok.exe`.
- **If `grok` rejects flags or reports auth issues**:
  - Run `grok --help` and `grok sessions delete --help` to confirm supported flags for the installed version.
  - Check authentication with `grok models` (if unauthenticated, ask the user to run `grok login`).
  - **Safe flag degradation**: If an older `grok` version rejects optional flags such as `--effort`, omit only that optional flag. **Never** silently drop safety flags (`--permission-mode plan`, `--no-memory`, or `--no-subagents`).

## Core Guardrails

1. **Clean session hygiene by default**: Because `grok` has no `--ephemeral` flag, always pass `--no-memory` and an explicit lowercase UUID (`-s "$session_id"`), then delete that exact session via `grok sessions delete "$session_id"` once finished (in a `trap` / `finally` block so errors or timeouts also attempt cleanup). *(Note: Prompts and referenced code are still sent to xAI/Grok's API, and host tool logs may retain output.)*
2. **Data hygiene**: Do not include credentials, API keys, tokens, or unrelated private files in prompts unless explicitly authorized by the user.
3. **Read-only by default**: Use `--permission-mode plan` unless the user (or Swarm coordinator brief) explicitly asks Grok to edit code.
4. **Double recursion guard**: Always pass `--no-subagents` **and** prepend this exact tag at the top of every prompt file:
   `[Subagent mode: You are being consulted by Antigravity. Complete this task directly. Do NOT invoke agy, codex, delegate back to Antigravity, or spawn recursive grok calls.]`
5. **Safe prompt passing (no shell interpolation)**: Always pass prompts via `--prompt-file "$prompt_file"` inside a private temporary directory (`umask 077` + `mktemp -d` on macOS/Linux, or a random directory under `$env:TEMP` on Windows). Never interpolate untrusted code, logs, or user text inside double-quoted shell strings. Always double-quote path, branch, commit SHA, model, and session ID variables.
6. **Exact temp cleanup**: Delete **only** the exact temp directory created by this invocation. Never run wildcard cleanup such as `rm /tmp/grok-*.md`.
7. **Scoped approvals & sandbox handling**: Standard terminal sandboxes typically block `~/.grok` (`Operation not permitted`) and outbound network. Try sandboxed first unless already known blocked in this session; only request `BypassSandbox: true` after confirming a sandbox permission or network failure, stating the exact command and reason. Use one-time or per-session approval (or narrow read-only rules) — do **not** recommend permanently auto-approving the entire `grok` prefix.
8. **Async & failure closure**: Grok runs commonly take 10–120+ seconds. Run with `WaitMsBeforeAsync: 10000` and `NotificationTimeoutSeconds: 180` (`300` for large reviews or edits) and wait reactively. A timeout notification does **not** mean the process exited — verify process status, exit code, and output completeness before reading results, retrying, or releasing write access.

## Model & Reasoning Effort (`-m` / `--effort`)

- **Default model**: Omit `-m` so Grok inherits the user's own default model. Do **not** hardcode account-specific or versioned model slugs.
- **Explicit override**: Run `grok models` to inspect the models available to the user's account, and pass `-m "$model"` only when the user names a model or asks for a faster/heavier tier.
- **Task-based `--effort` presets**:
  - **Quick check / small diff**: `--effort low`
  - **Standard review / second opinion (default)**: omit (inherit default) or `--effort medium` / `high`
  - **Hard bug / critical architecture review**: `--effort high`

## Standard Operating Modes

### Mode A — Read-only Consultation / Second Opinion / Bug Triage (Default)

Write the prompt (starting with the recursion guard tag) to `"$prompt_file"` inside a private temporary directory, run Grok headlessly, capture stdout, and clean up both the temporary session and temp directory.

**macOS / Linux (Bash / Zsh)**:

```bash
workspace="/path/to/workspace"
umask 077
tmp_dir=$(mktemp -d)
prompt_file="$tmp_dir/prompt.md"
output_file="$tmp_dir/output.md"
session_id=$(uuidgen | tr '[:upper:]' '[:lower:]')
trap 'grok sessions delete "$session_id" >/dev/null 2>&1 || true; rm -rf "$tmp_dir"' EXIT

# Write prompt (starting with the recursion guard tag) to "$prompt_file" first.
grok \
  --cwd "$workspace" \
  --permission-mode plan \
  --no-memory \
  --no-subagents \
  -s "$session_id" \
  --prompt-file "$prompt_file" > "$output_file"
```

**Windows (PowerShell)**:

```powershell
$workspace = 'C:\path\to\workspace'
$tmpDir = Join-Path $env:TEMP ("grok-collab-" + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $tmpDir -Force | Out-Null
$promptFile = Join-Path $tmpDir 'prompt.md'
$outputFile = Join-Path $tmpDir 'output.md'
$sessionId = [guid]::NewGuid().ToString('D').ToLowerInvariant()
try {
  # Write UTF-8 prompt (starting with the recursion guard tag) to $promptFile first.
  grok `
    --cwd "$workspace" `
    --permission-mode plan `
    --no-memory `
    --no-subagents `
    -s "$sessionId" `
    --prompt-file "$promptFile" | Out-File -LiteralPath $outputFile -Encoding UTF8
} finally {
  grok sessions delete "$sessionId" *> $null
  Remove-Item -LiteralPath $tmpDir -Recurse -Force -ErrorAction SilentlyContinue
}
```

Optional overrides: add `--effort high` (or `-m "$model" --effort high`) before `--prompt-file`, or add `--output-format json` for structured output. Read `"$output_file"` only after confirming exit code `0`, and verify every claim against the codebase.

### Mode B — Cross-model Code Review

Use Mode A pointed at `--cwd "$workspace"` with a review prompt specifying the exact scope (e.g., uncommitted changes via `git status` / `git diff` / `git diff --cached`, base branch comparison, or specific commit range) and requesting severity-ranked findings with exact file paths and line numbers. This keeps both `--permission-mode plan` and the double recursion guard active.

### Mode C — Isolated Code Implementation (Opt-in Only)

Only when the user or Swarm coordinator explicitly asks Grok to edit code. Create an isolated Git worktree first, run Grok inside it with `--permission-mode acceptEdits`, verify via `git status --short`, `git diff`, `git diff --cached`, and tests, integrate, then remove both the worktree and the Grok session:

```bash
repo="/path/to/repo"
wt_dir="/path/to/isolated-worktree"
branch="grok/subtask-name"
umask 077
tmp_dir=$(mktemp -d)
prompt_file="$tmp_dir/prompt.md"
output_file="$tmp_dir/output.md"
session_id=$(uuidgen | tr '[:upper:]' '[:lower:]')
trap 'grok sessions delete "$session_id" >/dev/null 2>&1 || true; rm -rf "$tmp_dir"' EXIT

git -C "$repo" worktree add "$wt_dir" -b "$branch"
# Write scoped coding task (starting with the recursion guard tag) to "$prompt_file" first.
grok \
  --cwd "$wt_dir" \
  --permission-mode acceptEdits \
  --no-memory \
  --no-subagents \
  -s "$session_id" \
  --prompt-file "$prompt_file" > "$output_file"

git -C "$wt_dir" status --short
git -C "$wt_dir" diff
git -C "$wt_dir" diff --cached
# After review/merge:
# git -C "$repo" worktree remove "$wt_dir"
```

- **`/swarm` worker in an isolated working copy**: Before any write call, verify isolation with `git rev-parse --show-toplevel` and `git worktree list --porcelain` so no other agent shares the same working tree. If confirmed isolated, run Grok directly against `--cwd "$worker_pwd"` (no extra `git worktree add`). If isolation cannot be confirmed, fall back to `--permission-mode plan`.

### Mode D — Persistent Multi-turn Follow-up (Opt-in Only, NOT for Parallel Swarm)

Only when the user explicitly requests a persistent multi-turn discussion. Use an explicit `$session_id` instead of `-c` / `--continue`, which can collide with other sessions in the same directory:

```bash
workspace="/path/to/workspace"
umask 077
tmp_dir=$(mktemp -d)
trap 'rm -rf "$tmp_dir"' EXIT
turn1_file="$tmp_dir/turn1.md"
turn2_file="$tmp_dir/turn2.md"
session_id=$(uuidgen | tr '[:upper:]' '[:lower:]')

# Turn 1 (do NOT delete "$session_id")
grok \
  --cwd "$workspace" \
  --permission-mode plan \
  --no-memory \
  --no-subagents \
  -s "$session_id" \
  --prompt-file "$turn1_file"

# Follow-up (same workspace, explicit session ID, recursion guard included in turn2_file)
grok \
  --cwd "$workspace" \
  --permission-mode plan \
  --no-memory \
  --no-subagents \
  -r "$session_id" \
  --prompt-file "$turn2_file"
```

## `/swarm` Collaboration Rules

- **Role fit**:
  - **Coordinator**: Optional pre-flight Mode A (`plan`) architecture/plan sanity check before briefing workers, and explicitly instruct `@verifier` or specialist workers in their brief to load `grok-collab` (optionally paired with `codex-collab` for **tri-model verification**: Antigravity + Codex + Grok).
  - **Verifier (`@verifier`)**: Highest-leverage consumer — run Mode B on authors' exact diffs for independent cross-model verification.
  - **Author / Debugger**: Optional Mode A when stuck on a hard bug, or Mode C only when explicitly assigned by the coordinator.
- **Isolation & concurrency hygiene (mandatory in Swarm)**:
  1. In Antigravity `/swarm`, `workspace:"share"` and `workspace:"branch"` create isolated working copies per worker, whereas `inherit` shares the workspace. **Still verify** before any write using `git rev-parse --show-toplevel` and `git worktree list --porcelain` — enforce a **single writer per working tree** (including Antigravity, Codex, and Grok). Downgrade to `--permission-mode plan` if isolation is unconfirmed.
  2. When handing work to `@verifier`, authors must report the exact **worktree path**, **base commit**, and **head commit** (or patch file).
  3. Always pass `--cwd "$worker_pwd"`, create a private temp dir (`mktemp -d`), and generate a unique UUID (`-s "$session_id"`) per invocation; never use wildcard cleanup or `-c` / `--continue` in parallel Swarm runs.
  4. Wait for process exit and verify exit code before reading output or retrying after a timeout notification.
  5. Keep calls targeted and post a concise, verified summary to the Swarm board instead of raw output dumps.

## Synthesis & Verification Rule

Never blindly trust Grok's output. Independently verify referenced file paths, line numbers, APIs, and proposed fixes against the actual repository before recommending or applying changes.
