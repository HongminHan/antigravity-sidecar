# Antigravity Codex & Grok Collab Plugin

一个轻量的 **Google Antigravity 插件**，内含 `codex-collab` 与 `grok-collab` 两个 Skill，让 Antigravity 日常对话、子代理以及 `/swarm` 团队（Coordinator / `@verifier` / Worker）都能直接调用本地 **OpenAI Codex CLI** 和/或 **xAI Grok Build CLI**，做跨模型（甚至三模型）Code Review、架构第二意见、疑难 Bug 排查或隔离写代码——无需安装 Orca、T3Code 等第三方套壳 App。

## 特点

- **按需选用，双 CLI 齐备**：装 Codex CLI 就能用 `codex-collab`，装 Grok Build CLI 就能用 `grok-collab`，两个都装即可做 Antigravity + Codex + Grok 三模型交叉审查。
- **默认不持久化临时会话**：
  - `codex-collab` 默认使用 `codex --no-daemon exec --ephemeral`，不污染 Codex 桌面 App 左侧栏或 `codex resume` 历史。
  - `grok-collab` 默认传 `--no-memory` 与显式 UUID，并在结束时通过 `grok sessions delete` 自动清理本次临时会话。
- **默认只读安全**：除明确要求改代码外，Codex 一律 `-s read-only`、Grok 一律 `--permission-mode plan`；需要写代码时优先由外部创建独立 Git worktree 再写入。
- **原生适配 `/swarm`**：内置工作树核验、单写者约束、独立私有临时目录与显式审查范围交接规范，尤其适合让 `@verifier` 做独立跨模型 / 双盲 Review。
- **防递归守卫**：
  - `codex-collab` 在自定义提示词模式（Mode A / C / D）中注入防递归标记（原生 `codex exec review` 不支持附加自定义提示词）。
  - `grok-collab` 同时启用 `--no-subagents` 与提示词前缀双重防递归守卫。
- **安全传参 & 跨平台**：动态提示词统一通过 `stdin`（Codex）或 `--prompt-file`（Grok）传递，避免 Shell 引号/注入风险，并同时提供 macOS / Linux（Bash/Zsh）和 Windows PowerShell 写法。
- **动态兼容模型与思考强度**：默认继承用户本地配置（不写死账号专属模型名），并支持按任务动态指定 `-m` 与 `--effort`。

> **隐私提示**：会话清理/`--ephemeral` 仅控制本地会话历史；调用时提示词与被引用的代码仍会分别发送至 OpenAI API 或 xAI/Grok API，且宿主工具日志或终端输出可能保留记录。请勿在未确认的情况下发送密钥、Token 等敏感信息。

## 前置条件

按你想使用的模型安装对应 CLI 即可（至少装一个）：

1. 已安装 [Google Antigravity](https://antigravity.google)。
2. 已安装 Git（隔离 worktree 和原生 `review` 需要）：
   ```bash
   git --version
   ```
3. **OpenAI Codex CLI**（用于 `codex-collab`）：
   ```bash
   # macOS Homebrew 或跨平台 npm，二选一
   brew install --cask codex
   # 或: npm i -g @openai/codex

   # 检查版本与登录状态（未登录请先执行 codex login）
   codex --version
   codex login status
   ```
4. **xAI Grok Build CLI**（用于 `grok-collab`，注意需独立安装 CLI，`Grok Build.app` 不自带无头命令行）：
   ```bash
   # macOS / Linux
   curl -fsSL https://x.ai/cli/install.sh | bash
   # Windows PowerShell: irm https://x.ai/cli/install.ps1 | iex

   # 检查版本、登录并查看账号可用模型
   grok --version
   grok login
   grok models
   ```

## 安装

> [!IMPORTANT]
> **请安装到 `~/.gemini/config/plugins/` 下，切勿安装到 `~/.agents/skills/`！**
> 因为 Codex CLI 也会扫描 `~/.agents/skills/`，如果放在共享目录里，Codex 自己也会读到这些 Skill，造成不必要的上下文噪音。

### macOS / Linux

```bash
git clone https://github.com/HongminHan/antigravity-codex-collab.git ~/.gemini/config/plugins/codex-collab
```

### Windows (PowerShell)

```powershell
git clone https://github.com/HongminHan/antigravity-codex-collab.git "$env:USERPROFILE\.gemini\config\plugins\codex-collab"
```

安装完成后，打开 Antigravity 左侧栏 **Plugins > Installed** 即可看到 **Codex & Grok Collab** 并随时一键开关（若 UI 列表暂未刷新，重启一次桌面 App 即可）。

### 最小验证（可选）

```bash
# Codex 只读冒烟测试
printf '%s\n' 'Reply with exactly: OK' | codex --no-daemon exec --ephemeral -s read-only --skip-git-repo-check -

# Grok 只读冒烟测试（记得替换为新 UUID 或在测试后删掉）
tmp_prompt=$(mktemp) && printf '%s\n' 'Reply with exactly: OK' > "$tmp_prompt" && sid=$(uuidgen | tr '[:upper:]' '[:lower:]') && grok --permission-mode plan --no-memory --no-subagents -s "$sid" --prompt-file "$tmp_prompt" && grok sessions delete "$sid" && rm -f "$tmp_prompt"
```

## 目录结构

```text
antigravity-codex-collab/
├── plugin.json
├── README.md
├── LICENSE
├── assets/
│   └── logo.svg
└── skills/
    ├── codex-collab/
    │   └── SKILL.md
    └── grok-collab/
        └── SKILL.md
```

## 使用示例

### 日常对话

- 「让 Codex 审一下当前未提交的改动，看看有没有边界条件或 Bug」
- 「让 Grok 快速看一眼这段改动（`low` 思考强度）」
- 「把这份架构方案同时发给 Codex 和 Grok 挑刺，汇总对比给我」
- 「让 Codex / Grok 在独立 worktree 里实现 XXX 模块并补上测试」

### `/swarm` 团队协作

- 「启动一个 `/swarm`，让 `@verifier` 同时调用 Codex 和 Grok 对 author 提交的 worktree diff 做独立双盲审查」
- 「在 `/swarm` 派发前，先用 Codex 或 Grok（只读 + `high`）过一遍架构计划」

## 常见问题

### 1. 首次调用时提示权限或网络被拦截？
Antigravity 的终端命令默认在无网沙箱中运行，而 `codex` / `grok` 都需要读取各自的用户配置目录（`~/.codex/`、`~/.grok/`）并联网调用 API。建议默认使用**单次授权**或**当前会话授权**（不要永久放行整个 `codex` / `grok` 命令前缀，以免同时放行写模式或危险参数）。

### 2. macOS 提示 Codex `model_not_in_accessible_catalog` 或参数不支持？
这可能来自 `PATH` 中较旧的 `codex` CLI，也可能来自账号权限或 `~/.codex/config.toml` 的模型配置。可以按顺序排查：
- 升级 CLI：`brew upgrade --cask codex`（或 `npm i -g @openai/codex@latest`）
- 检查 `~/.codex/config.toml` 中的默认模型设置，并执行 `codex login status`
- 如果安装了 ChatGPT / Codex 桌面 App，也可直接改用其内置二进制：
  `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`

### 3. 刚装完 `grok`，终端提示 `grok: command not found`？
重启一下终端即可；也可以直接使用 `~/.local/bin/grok`（macOS/Linux）或 `$env:USERPROFILE\.grok\bin\grok.exe`（Windows）。

### 4. 非 Git 目录也能用吗？
可以。`codex exec review` 需要在 Git 仓库内执行；在非 Git 目录下，`codex-collab` 会自动回退为 `codex exec --ephemeral -s read-only --skip-git-repo-check`，`grok-collab` 可直接使用 `--permission-mode plan`。

## License

[MIT](./LICENSE)
