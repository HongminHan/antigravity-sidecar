# Antigravity Codex Collab Plugin

一个轻量的 **Google Antigravity 插件**，让 Antigravity 日常对话、子代理以及 `/swarm` 团队（Coordinator / `@verifier` / Worker）都能直接调用本地 **OpenAI Codex CLI**，做跨模型 Code Review、架构第二意见、疑难 Bug 排查或隔离写代码——无需安装 Orca、T3Code 等第三方套壳 App。

## 特点

- **默认不持久化会话**：默认使用 `codex --no-daemon exec --ephemeral`，不将临时会话落盘到 `~/.codex/`，也不会污染 Codex 桌面 App 左侧栏或 `codex resume` 历史。
- **默认只读安全**：除明确要求改代码外，一律使用 `-s read-only`；需要写代码时优先由外部创建独立 Git worktree 再以 `--ephemeral` 写入（若使用 Codex 托管的 `--worktree`，需移除 `--ephemeral` 且会持久化会话）。
- **原生适配 `/swarm`**：内置工作树核验、单写者约束、独立私有临时目录与显式审查范围交接规范，尤其适合让 `@verifier` 做独立跨模型 Review。
- **防递归守卫**：所有基于自定义提示词的调用（Mode A / C / D）都会注入禁止反向调用 `agy` 或递归调 `codex` 的标记；原生 `codex exec review` 不支持附加自定义提示词，需要守卫时可自动切到 Mode A。
- **安全传参 & 跨平台**：动态提示词统一通过 `stdin` 传递，避免 Shell 引号/注入风险，并同时提供 macOS / Linux（Bash/Zsh）和 Windows PowerShell 写法。
- **动态兼容模型与思考强度**：默认继承用户本地 `~/.codex/config.toml`，并支持按任务动态传 `-m` 与 `--effort`（`low` / `medium` / `high` / `xhigh` 等）。

> **隐私提示**：`--ephemeral` 仅控制 Codex 本地会话文件持久化；调用时提示词与被引用的代码仍会通过本机 Codex CLI 发送至 OpenAI API，且宿主工具日志或终端输出可能保留记录。请勿在未确认的情况下发送密钥、Token 等敏感信息。

## 前置条件

1. 已安装 [Google Antigravity](https://antigravity.google)。
2. 已安装 Git（隔离 worktree 和原生 `review` 需要）：
   ```bash
   git --version
   ```
3. 已安装并登录 OpenAI Codex CLI：
   ```bash
   # 安装（macOS Homebrew 或跨平台 npm，二选一）
   brew install --cask codex
   # 或: npm i -g @openai/codex

   # 检查版本与登录状态（未登录请先执行 codex login）
   codex --version
   codex login status
   ```

## 安装

> [!IMPORTANT]
> **请安装到 `~/.gemini/config/plugins/` 下，切勿安装到 `~/.agents/skills/`！**
> 因为 Codex CLI 也会扫描 `~/.agents/skills/`，如果放在共享目录里，Codex 自己也会读到这个 Skill，造成不必要的上下文噪音。

### macOS / Linux

```bash
git clone https://github.com/HongminHan/antigravity-codex-collab.git ~/.gemini/config/plugins/codex-collab
```

### Windows (PowerShell)

```powershell
git clone https://github.com/HongminHan/antigravity-codex-collab.git "$env:USERPROFILE\.gemini\config\plugins\codex-collab"
```

安装完成后，打开 Antigravity 左侧栏 **Plugins > Installed** 即可看到 **Codex Collab** 并随时一键开关（若 UI 列表暂未刷新，重启一次桌面 App 即可）。

### 最小验证（可选）

安装后可在终端跑一次只读冒烟测试，确认 Codex 鉴权与 `--ephemeral` 可正常使用：

```bash
printf '%s\n' 'Reply with exactly: OK' | codex --no-daemon exec --ephemeral -s read-only --skip-git-repo-check -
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
    └── codex-collab/
        └── SKILL.md
```

## 使用示例

### 日常对话

- 「让 Codex 审一下当前未提交的改动，看看有没有边界条件或 Bug」
- 「问问 Codex 这套重构方案有没有更好的思路，用 `high` 思考强度」
- 「这个 Bug 排查卡住了，整理一下上下文让 Codex 给个第二意见」
- 「让 Codex 在独立 worktree 里实现 XXX 模块并补上测试」

### `/swarm` 团队协作

- 「启动一个 `/swarm`，让 `@verifier` 使用 Codex 对 author 提交的 worktree diff 做一次独立跨模型 Review」
- 「在 `/swarm` 派发前，先用 Codex（只读 + `high`）过一遍架构计划」

## 常见问题

### 1. 首次调用时提示权限或网络被拦截？
Antigravity 的终端命令默认在无网沙箱中运行，而 `codex` 需要读取 `~/.codex/` 配置并联网调用 API。建议默认使用**单次授权**或**当前会话授权**（不要永久放行整个 `codex` 命令前缀，以免同时放行写模式或危险参数）。

### 2. macOS 提示 `model_not_in_accessible_catalog` 或不支持 `--ephemeral` / `--effort`？
这可能来自 `PATH` 中较旧的 `codex` CLI，也可能来自账号权限或 `~/.codex/config.toml` 的模型配置。可以按顺序排查：
- 检查并升级 CLI：`brew upgrade --cask codex`（或 `npm i -g @openai/codex@latest`）
- 检查 `~/.codex/config.toml` 中的默认模型设置，并执行 `codex login status`
- 如果安装了 ChatGPT / Codex 桌面 App，也可直接改用其内置二进制（Skill 中已包含该兜底说明）：
  `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`

### 3. 非 Git 目录也能用吗？
可以。`codex exec review` 需要在 Git 仓库内执行；如果在非 Git 目录下，Skill 会自动回退为 `codex exec --ephemeral -s read-only --skip-git-repo-check`。

## License

[MIT](./LICENSE)
