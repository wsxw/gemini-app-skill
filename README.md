# gemini-app-skill

> **个人自用版本**：用于把本机 macOS `/Applications/Gemini.app`（Task 模式）当作后台子代理调用的 Agent Skill。

本仓库基于以下两个开源项目综合修改而来，仅包含 **Skill 文档与工作流规程**（不包含底层运行时二进制或源码）：

- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)：底层运行时基准（Python CLI / 零依赖并发 stdio MCP、`wait_seconds=145` 防 3 分钟超时优雅转 `running`、内置五段式 Quality Gate 机检、macOS 锁屏/多账号/草稿保护等稳定性机制）。
- [ninehills/gemini-dock](https://github.com/ninehills/gemini-dock)：参考了其 Progressive Disclosure（渐进式披露）Skill 目录结构、`MAYBE_SENT` 等安全红线、Git Worktree 并行隔离与验绿原子合并思路，以及后台自动隐藏窗口的理念。

## 目录结构

```text
skills/gemini-app/
├── SKILL.md                          # 主索引（116 行）：路由、预检、分级模型与任务书、LRO 主流程、红线
└── references/
    ├── brief-templates.md            # 模板 A（编码五段式质检）/ 模板 B（轻量调研）/ 模板 C（追问）与源码级避坑清单
    ├── cli-mcp-and-ops.md            # 3 工具 MCP Schema、全量 CLI 子命令、运行时常量、LaunchAgent 与 AUTO_HIDE 运维
    ├── parallel-worktree.md          # 6 步 Git Worktree 并行委托、范围审计与门控原子合并/回滚手册
    └── troubleshooting.md            # 全退出码矩阵（0, 2, 10–19, 124, 130）、TCC/锁屏/MAYBE_SENT/升级防覆盖指南
```

## 相对原版的主要改进

1. **Progressive Disclosure 分层**：将原版 47 行单文件拆为精炼主 `SKILL.md` + 4 份按需 `references/`，节省常驻上下文。
2. **能力感知路由（Capability-Aware Routing）**：明确适合派给 Gemini.app 的任务（局部修改、单测、仓内阅读、`google:search`）与默认留在主代理的任务（跨模块架构、高思考强度排障、宿主机 `git push` / `npm install` / `gh` / `ssh`）。
3. **分级激活内置 Quality Gate**：编码/重构/测试/调试任务书默认嵌入精确 ASCII `状态: ok|partial|blocked` 与独立 `## 验收标准`，自动触发 `hejingzhouai/geminidock` 内置的五段式机检与最多 2 轮自动追问；纯调研/阅读任务使用轻量模板避免误拦截。
4. **分级默认模型映射**：编码/重构/测试/调试默认传 `model="Neon"`（单子串匹配），纯调研/阅读留空沿用当前 UI 模型，用户显式指定优先。
5. **补齐预检、隐藏命令与安全红线**：优先走 `gemini-app` MCP，派前用毫秒级只读 `pool-free --json` 预检、追问前用 `conv-health --json` 检查；补充 `conv-activity`、`read-model`、`rename-conv`、`--steer-file`、`doctor.sh` 与全部退出码排障；明确 `MAYBE_SENT`（退出码 `14`）与 `status: "running"` 严禁重派。
6. **规程层多任务并行**：在 `references/parallel-worktree.md` 中沉淀 2–3 路 Git Worktree 隔离并行委托、`owned_paths` 互斥审计、全绿拓扑 `merge --no-ff` 与失败回滚流程。
7. **静默常驻运维说明**：记录配套的登录静默 LaunchAgent（`RunAtLoad=true`、`KeepAlive=false`）与可选本地 `GEMINI_APP_AUTO_HIDE` 补丁说明（注意：该环境变量需自行给 `ax_helper.swift` 合入相应补丁，原版上游未内置）。

## 使用与安装

前提：本机已安装并配置 [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) 运行时（`~/.local/share/geminidock/`、`~/.local/bin/gemini-app-run` 与 `gemini-app` MCP）。

```bash
git clone https://github.com/wsxw/gemini-app-skill.git
mkdir -p ~/.agents/skills
ln -sfn "$(pwd)/gemini-app-skill/skills/gemini-app" ~/.agents/skills/gemini-app
```

> **重要提示**：
> - 请安装在 `~/.agents/skills/gemini-app`（可供 Antigravity / Codex 等宿主发现），**切勿**放入 `~/.gemini/config/skills/`，避免 Gemini.app 自身读到该 Skill 产生递归自调用。
> - 本版本按个人习惯预设了 `model="Neon"`、五段式模板等偏好；若未来运行 `geminidock` 的 `scripts/setup-agent.sh`，它会覆盖 `~/.agents/skills/gemini-app/SKILL.md`，升级前请先保留备份或使用软链管理。

## 开源协议

[MIT License](./LICENSE) — 感谢 [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) 与 [ninehills/gemini-dock](https://github.com/ninehills/gemini-dock) 两个优秀的开源项目。
