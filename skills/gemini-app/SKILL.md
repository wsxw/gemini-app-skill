---
name: gemini-app
description: 把本机代码编写、重构、单元测试、排查调试、仓内调研与文档阅读任务委托给 macOS Gemini.app（Task 模式）后台执行；覆盖单任务派发、长任务异步轮询（LRO）、同会话 followup 追问以及基于 Git Worktree 的多任务并行委托。通过 `gemini-app` MCP（`dispatch`/`followup`/`status`）或 `~/.local/bin/gemini-app-run` CLI 调度。
---

# 用本机 Gemini App 当子代理

基于 `hejingzhouai/geminidock`（`~/.local/share/geminidock/`），通过原生 `AXUIElement` 与会话复用池（`conv_pool.json`）在纯后台调用 `/Applications/Gemini.app` 的 Task 模式。全程零反代、不碰剪贴板，产物落在 `<项目>/.gemini-task/<task_id>/result.md`。

## 1. 能力感知路由（Capability-Aware Routing）

| 适合派给 Gemini.app（分担主代理额度） | 默认留在宿主主代理执行 |
| :--- | :--- |
| 明确边界的局部修改、小功能实现、Bug 修复 | 跨多模块架构设计、大型跨文件重构 |
| 补齐单元测试、类型标注、注释与文档整理 | 需要 High / XHigh 思考强度的深度排障 |
| 仓内代码阅读、日志梳理、结构分析 | 宿主机联网与鉴权命令：`git push`、`npm install`、`pip`、`gh`、`ssh` |
| 公开资料检索与网页阅读（内置 `google:search` / `google:browse`） | 强上下文连续性或需精细人工审批的主线开发 |

若用户明确坚持把右侧场景交给 Gemini.app，按用户要求执行，但先简短提示对应风险（无 effort 调节、无宿主机钥匙串/外网权限）。

## 2. 通道优先级与派前预检（Channel Priority & Preflight）

- **任务生命周期 MCP 优先**：`dispatch` / `followup` / `status` 一律优先调 `gemini-app` MCP；未挂载 MCP 时再回退 `gemini-app-run`。
- **预检与运维走 CLI**：统一使用 `~/.local/bin/gemini-app-run`（若 `PATH` 已含 `~/.local/bin` 也可简写 `gemini-app-run`）。

派发前先执行只读毫秒级预检（不触碰 Gemini UI、不抢前台）：

```bash
~/.local/bin/gemini-app-run pool-free --dir <目标目录> --json
```

按返回字段分流：
- `folder_mode == "unconnected"`：停下并引导用户在 Gemini.app **「设置 -> 任务 -> 关联的文件夹」** 添加其顶层父目录（如 `~/work` 或 `~/Projects`），勿擅自弹出系统文件选择框。
- `free_count == 0`（且已连接）：执行 `~/.local/bin/gemini-app-run prepare-pool --dir <mount_dir> --count 2` 预建空闲槽位后再派发。
- `free_count > 0`：可直接派发。

## 3. 分级任务书与默认模型映射（Tiered Brief & Model）

| 任务类型 | 默认 `model` 参数 | 任务书格式（详见 `references/brief-templates.md`） |
| :--- | :--- | :--- |
| 编码 / 重构 / 测试 / 排查调试 | `"Neon"`（单个子串，大小写不敏感） | **模板 A（五段式 Quality Gate）**：含精确 ASCII `状态: ok|partial|blocked`、独立 `## 验收标准` 与末行 `DONE` |
| 纯调研 / 文档 / 仓内代码阅读 | **省略 `model`**（沿用当前 UI 模型或 `GEMINI_APP_DEFAULT_MODEL`） | **模板 B（轻量格式）**：**不得**包含 `状态: ok|partial|blocked`，含结构化发现、文件行号与末行 `DONE` |
| 任何用户显式指定的模型 | **用户指定优先**，覆盖上述默认值 | 按任务类型选用模板 A 或 B |

规则要点：
- `model` 仅传**单个子串**（如 `"Neon"`、`"Hydrogen"`），**严禁**传逗号分隔回退列表（如 `"Pro,Thinking"`）。
- `状态: ok|partial|blocked` 触发 `gemini-app-run` 的自动质检（`check_result_quality`），纯调研任务省略它可避免无谓追问。

## 4. 单任务、异步长任务（LRO）与追问

### 新任务派发（`dispatch`）

调用 MCP 工具（`wait_seconds` 默认 `145`、上限 `165`，超时不杀进程并平滑返回 `running`）：

```text
dispatch(
  dir="<项目或 Worktree 绝对路径>",
  brief_text="<模板 A 或模板 B 正文>",
  timeout_min=20,
  model="Neon",          # 编码/重构/测试/调试传 "Neon"；纯调研/阅读省略
  background=false,      # 预计 >2 分钟或并行任务传 true
  wait_seconds=145
)
```

返回值处理：
- `status: "done"`：直接读取 `result` / `result_path`，保存 `conv_id` 供后续追问。
- `status: "running"`：任务已在后台继续执行，记下 `task_id`、`conv_id` 与 `result_path`，轮询 `status(task_id="<task_id>")` 直至完成；**严禁重新派发**。
- 预计超过 2 分钟的任务或 Git Worktree 多任务并行场景，直接传 `background=true`（2.5s 快速健康探测后立即返回 `running`）。

### 同会话追问（`followup`）

追问前（尤其间隔较久或不确定原会话状态时）先做健康检查：

```bash
~/.local/bin/gemini-app-run conv-health --conv-id <conv_id> --json
```

分流处理：
- 返回 `0`（健康且空闲）：调 MCP `followup(conv_id, dir, text, model, background, wait_seconds)`，使用模板 C 延续上下文并写新的 `result.md`。
- 退出码 `18`（会话不健康/忙碌/找不到）、`19`（会话已失联）或距上次结束已超过 2 小时保留期（`RESERVE_SECONDS=7200`）：**改用新 `dispatch`**，不再追问旧 `conv_id`。

### 查状态与 CLI 回退

- MCP：`status(task_id="<task_id>")` 返回结构化进度与最新 `result.md`；`status(all=true)` 查看历史列表。
- CLI 派发：`~/.local/bin/gemini-app-run --dir <目录> --brief <brief.md> --timeout 20 [--model Neon]`（退出码 `0` 时 stdout 末行为 `result.md` 路径）。
- CLI 追问：`~/.local/bin/gemini-app-run --dir <目录> --conv-id <conv_id> --brief <followup.md>`。
- CLI 观测：`~/.local/bin/gemini-app-run status --all`、`pool-status`、`check`。

## 5. 多任务并行委托（Git Worktree）

`gemini-app-run` 本身无内置多任务编排命令。需要并行执行 2–3 个互不重叠的编码子任务时，严格按 [references/parallel-worktree.md](references/parallel-worktree.md) 的 6 步流程操作：
1. 静态 DAG 拆分（互不重叠 `owned_paths`、明确 `verify_cmd`）。
2. `pool-free` 确认挂载并 `prepare-pool` 预留槽位。
3. 洁净基线检查后创建独立 Git Worktree（`.gemini-worktrees/<run_id>/<task_id>`）。
4. 并行 `dispatch(..., background=true)` 并轮询 `status(task_id)`，上游失败即 fail-fast 跳过下游。
5. 逐节点 `git diff --stat` 范围审计、跑 `verify_cmd` 并提交节点分支。
6. 全部成功后再拓扑原子合并与全仓回归；任一失败立即 `git reset --hard "$ORIG_HEAD"` 回滚。

## 6. 安全红线（Safety Red-Lines）

- **严禁在 `MAYBE_SENT`（退出码 `14`）或 `status: "running"` 时重派**：可能已在 UI 发出，必须先用 `status(task_id)` + `result_path` 对账，确认未收到再人工决定后续。
- **模型切换失败禁盲试**：报错时读取返回的 `available_models` 可选模型列表并向用户确认，勿反复用猜测名称重试。
- **禁擅自弹窗参数**：未经用户明确同意，**不得**传 `--allow-folder-menu` 或 `--allow-open-panel`（会弹出系统菜单/文件框并抢占前台焦点）。
- **防套娃红线**：**严禁**将本 Skill 复制到 `~/.gemini/config/skills/`，避免 Gemini.app 自身读到该 Skill 递归调用自己。
- **验收不轻信自报**：拿到 `result.md` 后，宿主主代理应自行核对 `git diff` / `git status` 并按需复跑关键验证命令。
- **升级防覆盖**：重装/升级 `geminidock` 时 `install.sh` 会覆盖 `ax_helper.swift`、`scripts/setup-agent.sh` 会覆盖 `SKILL.md`，务必留意 `.orig.bak` 备份。

## 7. 按需参考索引（On-Demand References）

仅在需要对应细节时按需读取，勿一次性全部加载：

- [references/brief-templates.md](references/brief-templates.md)：模板 A/B/C 与 `check_result_quality` 源码级自检避坑清单。
- [references/cli-mcp-and-ops.md](references/cli-mcp-and-ops.md)：3 工具 MCP Schema、完整 CLI 参数、运行时常量、LaunchAgent 与 `GEMINI_APP_AUTO_HIDE` 静默运维、环境变量及兼容警告。
- [references/parallel-worktree.md](references/parallel-worktree.md)：面向 `hejingzhouai/geminidock` 的 6 步 Git Worktree 并行委托与原子回滚手册。
- [references/troubleshooting.md](references/troubleshooting.md)：全退出码矩阵（`0..130`）、TCC/锁屏/`MAYBE_SENT`/槽位/草稿恢复与升级防覆盖指南。
