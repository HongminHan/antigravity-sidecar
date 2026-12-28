# Antigravity Codex Collab Plugin

一个轻量的 **Google Antigravity 插件**，让 Antigravity 日常对话、子代理以及 `/swarm` 团队（Coordinator / `@verifier` / Worker）都能直接调用本地 **OpenAI Codex CLI**，做跨模型 Code Review、架构第二意见、疑难 Bug 排查或隔离写代码——无需安装 Orca、T3Code 等第三方套壳 App。

## 特点

- **零痕迹默认配置**：默认使用 `codex --no-daemon exec --ephemeral`，不落盘会话文件，不会污染 Codex 桌面 App 左侧栏或 `codex resume` 历史。
- **默认只读安全**：除明确要求改代码外，一律使用 `-s read-only` 或 `review`；需要写代码时配合 `--worktree` 或 Swarm 隔离工作区避免冲突。
- **原生适配 `/swarm`**：内置并发卫生规范（显式 `-C`、独立临时文件、禁用 `resume --last`），尤其适合让 `@verifier` 做独立跨模型 Review。
- **防递归套娃**：每次调用自动注入禁止反向调用 `agy` 的标记。
- **动态兼容模型与思考强度**：默认继承用户本地 `~/.codex/config.toml`，并支持按任务动态传 `-m` 与 `--effort`（`low` / `medium` / `high` / `xhigh` 等）。

## 前置条件

1. 已安装 [Google Antigravity](https://antigravity.google)。
2. 已安装并登录 OpenAI Codex CLI：
   ```bash
   codex --version
   codex login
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

- 「启动一个 `/swarm`，让 `@verifier` 使用 Codex 对所有 author 的 diff 做一次独立跨模型 Review」
- 「在 `/swarm` 派发前，先用 Codex（只读 + `high`）过一遍架构计划」

## 常见问题

### 1. 首次调用时提示权限或网络被拦截？
Antigravity 的终端命令默认在无网沙箱中运行，而 `codex` 需要读取 `~/.codex/` 配置并联网调用 API。首次弹出权限确认时，选择 **Always allow** 放行 `codex` 命令前缀后，后续日常对话和 `/swarm` 调用就会顺滑无感。

### 2. macOS 提示 `model_not_in_accessible_catalog` 或不支持 `--ephemeral` / `--effort`？
通常是因为 `PATH` 里的 Homebrew `codex` 版本落后于 Codex 桌面 App 自带的版本。可以二选一解决：
- 升级 CLI：`brew upgrade --cask codex`（或 `npm i -g @openai/codex@latest`）
- 或将 `codex` 指向桌面 App 内置二进制（Skill 中也已包含该兜底说明）：
  `/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex`

### 3. 非 Git 目录也能用吗？
可以。`codex exec review` 需要在 Git 仓库内执行；如果在非 Git 目录下，Skill 会自动回退为 `codex exec -s read-only --skip-git-repo-check`。

## License

[MIT](./LICENSE)
