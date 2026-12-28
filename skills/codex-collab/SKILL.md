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

Delegate focused review, reasoning, or isolated coding subtasks to the local OpenAI Codex CLI (`codex`) without leaving clutter in the Codex Desktop App sidebar or `codex resume` history.

## CLI Discovery & Version Compatibility

- **Default binary**: Invoke `codex` from `PATH` (works across macOS, Linux, and Windows).
- **If `codex` is missing or fails with `model_not_in_accessible_catalog` / unknown flag errors**:
  - Suggest upgrading `codex` (e.g., `brew upgrade --cask codex` on macOS or `npm i -g @openai/codex@latest`).
  - On macOS, if the user has the ChatGPT/Codex Desktop App installed, fall back to its bundled binary if present:
    `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`
- **Older CLI fallback**: If a user's `codex` version rejects `--effort`, omit `--effort` and rely on their `~/.codex/config.toml` defaults.

## Core Guardrails

1. **Zero-trace by default**: Always run `codex --no-daemon exec --ephemeral ...` so calls do NOT persist session files to `~/.codex/` and do NOT appear in the Codex Desktop App sidebar or `codex resume`. Only omit `--ephemeral` when the user explicitly requests a persistent multi-turn session.
2. **Read-only by default**: Use `-s read-only` or `review` unless the user (or Swarm coordinator brief) explicitly asks Codex to modify code.
3. **Recursion guard**: Always prepend this exact tag to every prompt sent to Codex:
   `[Subagent mode: You are being consulted by Antigravity. Complete this task directly and do NOT invoke agy or delegate back to Antigravity.]`
4. **Auto-approvable command shape**: Start directly with `codex --no-daemon exec ...` (no `env` wrappers, no `$(...)`, no shell variables). For multi-line or long prompts, write the prompt to a unique temp file (e.g., `/tmp/codex-prompt-<unique>.md` on macOS/Linux, or the OS temp directory on Windows) with `write_file` and pass `- < /tmp/codex-prompt-<unique>.md`.
5. **Flag placement**:
   - `--no-daemon` is a top-level `codex` flag and MUST come **before** `exec`.
   - `--ephemeral`, `-s`, `-C`, `--worktree`, `--skip-git-repo-check`, `-m`, `--effort`, `-o` come **after** `exec` (and **before** `review` when invoking `exec review`).
6. **Sandbox & network**: `codex` reads `~/.codex` config/auth and calls OpenAI's API over the network. Standard terminal sandboxes typically block both (`Operation not permitted` or network denied). Attempt sandboxed first unless already known blocked in this session, then retry with `BypassSandbox: true` using the exact same `toolSummary`.
7. **Non-Git workspaces**: Add `--skip-git-repo-check` when running `codex exec` outside a Git repo. `codex exec review` requires a Git repo; outside a Git repo, fall back to Mode A (`-s read-only --skip-git-repo-check`).
8. **Async execution**: Codex calls commonly take 15–120+ seconds. Run with `WaitMsBeforeAsync: 10000` and `NotificationTimeoutSeconds: 180` (`300` for large reviews or edits), then wait reactively rather than polling.

## Model & Reasoning Effort (`-m` / `--effort`)

- **Default model**: Omit `-m` so Codex inherits the user's own default model from `~/.codex/config.toml`. Do NOT hardcode preview or account-specific model slugs.
- **Explicit model override**: Only pass `-m <MODEL>` when the user names a specific model or asks for a faster/heavier tier. To see which models the user's account currently supports, inspect `~/.codex/config.toml` or `~/.codex/models_cache.json` (or ask the user).
- **Task-based `--effort` presets** (place right after `exec`, and before `review`):
  - **Quick check / small diff**: `--effort low`
  - **Standard review / second opinion (default)**: omit (use user default) or `--effort medium` / `high`
  - **Hard bug / critical architecture review**: `--effort high` or `xhigh` (use `max` only for exceptionally hard problems)
  - **Avoid in subagent / Swarm calls unless explicitly requested**:
    - `ultra`: triggers nested delegation loops inside Codex, inflating latency and usage.
    - `persistent`: long-horizon autonomous mode prone to hitting background command timeouts.

## Standard Operating Modes

### Mode A — Read-only Consultation / Second Opinion / Bug Triage (Default)

Short prompt:

```bash
codex --no-daemon exec --ephemeral -s read-only -C /abs/workspace/path -o /tmp/codex-out-<unique>.md "[Subagent mode: You are being consulted by Antigravity. Complete this task directly and do NOT invoke agy or delegate back to Antigravity.] <concise prompt>"
```

Long or multi-line prompt:
1. Write the prompt (starting with the recursion guard tag) to `/tmp/codex-prompt-<unique>.md` using `write_file`.
2. Run:

```bash
codex --no-daemon exec --ephemeral -s read-only -C /abs/workspace/path -o /tmp/codex-out-<unique>.md - < /tmp/codex-prompt-<unique>.md
```

3. Read `/tmp/codex-out-<unique>.md` via `read_file`, verify claims against the codebase, then remove the temporary `/tmp/codex-*.md` files.

Optional override example: add `--effort high` (or `-m <MODEL> --effort xhigh`) right after `--ephemeral`.

### Mode B — Cross-model Code Review (Git Repo, Zero-trace)

Uncommitted changes:

```bash
codex --no-daemon exec --ephemeral -C /abs/workspace/path review --uncommitted
```

Against a base branch:

```bash
codex --no-daemon exec --ephemeral -C /abs/workspace/path review --base main
```

Specific commit:

```bash
codex --no-daemon exec --ephemeral -C /abs/workspace/path review --commit <SHA>
```

Optionally pass `--effort high` (or `-m <MODEL> --effort <LEVEL>`) before `review`, and pass `-o /tmp/codex-review-<unique>.md` after `review` when you want to read and clean up a saved copy.

### Mode C — Isolated Code Implementation (Opt-in Only)

Only when the user or Swarm coordinator explicitly asks Codex to edit code:

- **Regular session (shared working tree)**: Pass `--worktree -s workspace-write` so Codex writes inside its own managed Git worktree without colliding with Antigravity:
  ```bash
  codex --no-daemon exec --ephemeral -C /abs/workspace/path --worktree -s workspace-write -o /tmp/codex-out-<unique>.md "[Subagent mode: You are being consulted by Antigravity. Complete this task directly and do NOT invoke agy or delegate back to Antigravity.] <scoped coding task>"
  ```
- **`/swarm` worker already in an isolated `workspace:"share"` or `workspace:"branch"`**: Omit `--worktree` and pass `-C <worker_pwd> -s workspace-write` so changes land in that worker's isolated workspace. Inspect `git diff` and run tests before reporting.

### Mode D — Persistent Multi-turn Follow-up (Opt-in Only, NOT for Parallel Swarm)

Only when the user explicitly requests a multi-turn discussion with Codex:
1. Turn 1 (omit `--ephemeral`):
   ```bash
   codex --no-daemon exec -s read-only -C /abs/workspace/path -o /tmp/codex-out-<unique>.md "[Subagent mode: You are being consulted by Antigravity. Complete this task directly and do NOT invoke agy or delegate back to Antigravity.] <initial prompt>"
   ```
2. Follow-up:
   ```bash
   codex --no-daemon exec resume --last "<follow-up prompt>"
   ```

## `/swarm` Collaboration Rules

- **Role fit**:
  - **Coordinator**: Optional pre-flight Mode A (`read-only`) architecture/plan sanity check before briefing workers, and explicitly tell `@verifier` or specialist workers in their brief to load `codex-collab` when cross-model input helps.
  - **Verifier (`@verifier`)**: Highest-leverage consumer — run Mode B (`review`) on authors' diffs for independent cross-model verification.
  - **Author / Debugger**: Optional Mode A (`read-only`) when stuck on a hard bug, or Mode C only when explicitly assigned by the coordinator.
- **Concurrency hygiene (mandatory in Swarm)**:
  1. Always pass `-C <this_worker_pwd>` explicitly so Codex inspects this worker's exact workspace.
  2. Always use worker-unique temp paths (e.g., `/tmp/codex-out-<worker-name>-<ts>.md`) so parallel workers never overwrite each other's files.
  3. Never use `resume --last` in parallel Swarm runs — stay stateless (`--no-daemon exec --ephemeral`).
  4. Never run concurrent `workspace-write` Codex calls against the same directory.
  5. Keep calls targeted (skip trivial steps) and post a concise, verified summary to the Swarm board instead of raw output dumps.

## Synthesis & Verification Rule

Never blindly trust Codex's output. Independently verify referenced file paths, line numbers, APIs, and proposed fixes against the actual repository before recommending or applying changes.
