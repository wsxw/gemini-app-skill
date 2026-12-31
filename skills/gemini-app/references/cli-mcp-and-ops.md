# CLI、MCP、运行时常量与静默运维参考

本文档基于本机安装的 `~/.local/share/geminidock/mcp_server.py`（v1.2.0）与 `gemini-app-run` 源码核实。

---

## 1. MCP Server 完整 Schema（`mcp_server.py`）

- 传输：标准 stdio JSON-RPC 2.0（`protocolVersion: "2024-11-05"`，零第三方依赖，兼容 Python 3.9+）。
- 并发模型：`ThreadPoolExecutor(max_workers=8)` 处理 `tools/call`，长任务等待期间同一连接上的 `status` 与 `ping` 立即响应不阻塞。
- 关键默认：`DEFAULT_WAIT_SECONDS=145.0`、`BACKGROUND_PROBE_SECONDS=2.5`、`MAX_SYNC_WAIT_SECONDS=165.0`、`BRIEF_TTL_SECONDS=86400.0`。

### 工具 1：`dispatch`（派发新任务）

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- | :--- |
| `dir` | `string` | 是 | — | 目标项目文件夹（或 Worktree）绝对路径 |
| `brief_text` | `string` | 是 | — | 任务书正文内容 |
| `timeout` | `number` | 否 | `15` | 后台任务自身总超时（分钟） |
| `timeout_min` | `number` | 否 | — | 显式分钟别名，优先于 `timeout` |
| `model` | `string` | 否 | — | 单个模型名称子串（如 `"Neon"` / `"Hydrogen"`）；不传则沿用 `GEMINI_APP_DEFAULT_MODEL` 或当前 UI 模型 |
| `background` | `boolean` | 否 | `false` | `true` 时仅做 `2.5s` 健康检查即返回 `running` |
| `wait_seconds` | `number` | 否 | `145` | 同步等待秒数上限（最大 `165`）；超时**不杀进程**，平滑返回 `running` |

### 工具 2：`followup`（同会话追问）

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- | :--- |
| `conv_id` | `string` | 是 | — | 已有 Gemini.app 会话 ID |
| `dir` | `string` | 是 | — | 目标项目文件夹绝对路径 |
| `text` | `string` | 是 | — | 追问正文 |
| `timeout` / `timeout_min` / `model` / `background` / `wait_seconds` | 同 `dispatch` | 否 | 同上 | 含义与 `dispatch` 完全一致 |

### 工具 3：`status`（查询状态与回收结果）

| 参数 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :---: | :--- | :--- |
| `all` | `boolean` | 否 | `false` | 未传 `task_id` 时是否返回全部历史任务 |
| `task_id` | `string` | 否 | — | 任务 ID（如 `20261214-120416`）或 PID，返回结构化详情与最新 `result.md` 正文 |

### 返回 Payload 示例

完成态（`status == "done"`）：

```json
{
  "status": "done",
  "task_id": "20261230-165500",
  "result_path": "/abs/path/.gemini-task/20261230-165500/result.md",
  "conv_id": "c_xxxxxxxx",
  "result": "状态: ok\n...\nDONE\n",
  "model_tier": "Neon"
}
```

运行态（`background=true` 或超过 `wait_seconds` 优雅交接，`status == "running"`）：

```json
{
  "status": "running",
  "pid": 12345,
  "task_id": "20261230-165500",
  "conv_id": "c_xxxxxxxx",
  "result_path": "/abs/path/.gemini-task/20261230-165500/result.md",
  "log_path": "/tmp/gemini-app-run-state/mcp-logs/run-....log",
  "message": "任务已转入后台执行，请勿重派；稍后调用 status(task_id=...) 或读取 result_path 验收。"
}
```

---

## 2. `gemini-app-run` CLI 子命令与参数

可执行路径：`~/.local/bin/gemini-app-run`（软链至 `~/.local/share/geminidock/gemini-app-run`，别名 `geminidock`）。

### 子命令一览

| 子命令 | 用法与说明 |
| :--- | :--- |
| `resolve-mount` | `gemini-app-run resolve-mount --dir <d> [--json]` — 只读解析最深已连接父目录，返回 `folder_mode`（`exact`/`parent`/`unconnected`）、`mount_dir`、`target_dir`、`active_user_alias` |
| `pool-free` | `gemini-app-run pool-free --dir <d> [--json]` — 只读毫秒级查空闲槽位；有空闲退 `0`，否则退 `1` |
| `pool-status` | `gemini-app-run pool-status` — 查看 `conv_pool.json` 全部槽位状态、PID 与轮数 |
| `prepare-pool` | `gemini-app-run prepare-pool --dir <mount_dir> [--count N]` — 预建 `N` 个后台复用槽位（默认 `1`） |
| `connect-folder` | `gemini-app-run connect-folder --dir <父目录>` — 连接指定父目录 |
| `setup-roots` | `gemini-app-run setup-roots [父目录 ...]` — 批量预连推荐父目录（默认 `~/work` 与 `~/Projects`） |
| `conv-health` | `gemini-app-run conv-health --conv-id <id> [--json]` — 追问前检查会话是否健康且空闲 |
| `conv-activity` | `gemini-app-run conv-activity --conv-id <id>` — 非阻塞读取会话实时状态 JSON |
| `read-model` | `gemini-app-run read-model [--json]` — 只读探测当前模型档位是否 AX 可读 |
| `rename-conv` | `gemini-app-run rename-conv --conv-id <id> --title <标题>` — 侧栏改名（最长 `28` 字；依赖可见 `AXSheet`） |
| `dismiss-backup-prompt` | `gemini-app-run dismiss-backup-prompt` — 后台点击备份上限提示卡片的「继续」 |
| `status` | `gemini-app-run status [--all]` — 查看排队、运行中与最近任务记录 |
| `check` | `gemini-app-run check` — 检查辅助功能权限、Gemini.app 状态、当前账号、已连接目录与屏幕锁态 |
| `dump` | `gemini-app-run dump` — 输出 Gemini.app 当前 AX 树（排障用） |

### 直接派发参数（无子命令）

```bash
~/.local/bin/gemini-app-run \
  --dir <项目目录> --brief <brief.md> \
  [--model <单个模型子串>] \
  [--conv-id <conv_id>] \
  [--quality-gate] \
  [--conv-title <≤28字>] [--line <线名>] [--app-tag <4位编号>] \
  [--steer-file <插话信号文件>] \
  [--timeout 15] [--poll 2] \
  [--allow-folder-menu] [--allow-open-panel]
```

说明：
- `--allow-folder-menu` / `--allow-open-panel` 默认关闭以保持零浮窗零抢焦点，未经用户明确同意不得开启。
- 环境全面体检脚本：`bash ~/.local/share/geminidock/scripts/doctor.sh`。

---

## 3. 关键运行时常量

| 常量 | 数值 | 作用 |
| :--- | :--- | :--- |
| `RESERVE_SECONDS` | `7200`（2h） | 任务完成后会话为原主人保留 2 小时供 `followup`，到期回池复用 |
| `MAX_IDLE_CONVS_PER_MOUNT` | `3` | 每个挂载父目录最多保留 3 个空闲槽位，超额仅从 `conv_pool.json` 摘除 |
| `EXTEND_ACTIVE_WINDOW_SEC` | `600`（10m） | 判定 `.alive` / `result.md` / 目录活动仍在产出的窗口 |
| `EXTEND_STEP_SEC` | `1800`（30m） | 活跃产出时每次自动延时步长 |
| `MAX_TIMEOUT_MULTIPLIER` | `3.0` | 自动延时总上限为原始 `--timeout` 的 3 倍 |
| `MAX_CONTINUE_COUNT` | `2` | 无进展自动续跑连续上限 |
| `MAX_TOTAL_CONTINUE_COUNT` | `12` | 单任务总续跑硬上限 |
| `MAX_CONTINUE_SEND_FAILS` / `MAX_REDISPATCH_NEW_CONV` | `3` / `1` | 续跑连败 3 次后最多改开新对话重派 1 次（遇 `MAYBE_SENT` 禁止重派） |
| `NEEDS_ATTENTION_FAIL_SEC` | `300`（5m） | 停在「需要注意」等人确认满 5 分钟自动失败交回（退出码 `17`） |
| `CONV_LOST_THRESHOLD_SEC` | `600`（10m） | 侧栏找不到且任务目录 10 分钟无动静判失联（退出码 `19`） |
| `DISPATCH_TIMEOUT_SEC` | `480`（8m） | 派发阶段拿锁/选槽整体上限 |
| `APP_MAX_UPTIME_SEC` | `72000`（20h） | 无 busy 会话且无草稿时主动预防重启阈值（冷却 `1800s` / 30m） |
| `SLOW_CONV_STATUS_WINDOW` / `SLOW_CONV_STATUS_MEDIAN_SEC` | `5` / `15.0s` | 慢速故障重启判据（或连续 `SLOW_DISPATCH_TIMEOUT_STREAK=2` 次派发超时） |
| 草稿备份权限 | `0600` | 故障重启前若输入框有草稿，自动落盘至 `STATE_DIR/draft-backup-<ts>-<pid>.txt` |
| `MAX_QUALITY_FOLLOWUPS` | `2` | 质检未过同会话自动追问上限，超限降级为 `状态: partial` |
| `MAX_CONV_TITLE_CHARS` | `28` | 侧栏会话标题最大字数 |

---

## 4. 后台静默运维（LaunchAgent 与 `GEMINI_APP_AUTO_HIDE`）

### LaunchAgent 自启隐藏

配置路径：`~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist`
- 执行 `/usr/bin/open -g -j -a /Applications/Gemini.app`（后台隐藏启动，不抢前台）。
- 关键属性：`RunAtLoad=true`、**`KeepAlive=false`**（确保不与用户手动 `⌘Q` 或 20h 预防性重启对抗）。
- 常用管理命令（`<uid>` 为 `id -u` 输出）：

```bash
plutil -lint ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist
launchctl bootout gui/<uid> ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist
launchctl bootstrap gui/<uid> ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist
launchctl print gui/<uid>/com.geminidock.keep-gemini-hidden
```

### `GEMINI_APP_AUTO_HIDE` 环境变量

由 `ax_helper.swift` 在 `prepare-pool-slot`、`dispatch`、`continue-conv` 与 `stop-conv`/`click-stop` 前执行自动隐藏（**刻意跳过** `rename-conv` 及 `check`/`resolve-mount`/`composer-ready`/`conv-status`/`read-model`/`dump` 等只读探测）：

| 取值 | 行为 |
| :--- | :--- |
| `1`（默认） | `hide-and-minimize`：先隐藏应用消除动画，再最小化主窗口 |
| `hide-only` | 仅隐藏应用，不最小化主窗口 |
| `0` / `false` / `no` / `off` | 关闭自动隐藏 |

---

## 5. 常用环境变量表

| 变量名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `GEMINI_APP_DEFAULT_MODEL` | 空（沿用 UI 当前模型） | 未传 `--model` / MCP `model` 时的默认模型名 |
| `GEMINI_APP_QUALITY_GATE` | 自动（按 `brief.md` 字面量） | `1` 强制开启 / `0` 强制关闭五段式质检 |
| `GEMINI_APP_AUTO_HIDE` | `1`（`hide-and-minimize`） | 控制 `ax_helper` 自动隐藏模式 |
| `GEMINI_APP_RUN_STATE_DIR` | `/tmp/gemini-app-run-state` | 状态 JSON、`dispatch.lock`、`conv_pool.json` 与草稿备份目录 |
| `GEMINI_APP_RUN_BIN` | `<脚本目录>/gemini-app-run` | 覆盖 `mcp_server.py` 调用的 CLI 路径 |
| `GEMINI_APP_RUN_HELPER_BIN` | `<脚本目录>/gemini-ax-helper` | 覆盖原生 Swift 助手路径 |
| `GEMINI_APP_RUN_USER_ALIAS` | 自动读 `account_config` | 多账号时显式指定账号别名（如 `user2`） |
| `GEMINI_APP_RUN_PARENT_ROOTS` | `~/work:~/Projects` | 覆盖 `setup-roots` 默认推荐父目录 |
| `GEMINI_APP_RUN_RESERVE_SEC` | `7200` | 覆盖会话完成后保留秒数 |
| `GEMINI_APP_RUN_MAX_IDLE_PER_MOUNT` | `3` | 覆盖单挂载目录最大空闲槽位数 |
| `GEMINI_APP_MAX_POOL_BUSY_RETRIES` / `GEMINI_APP_POOL_BUSY_RETRY_WAIT_SECS` | `3` / `10` | `pool_all_busy` 重试次数与退避秒数 |
| `GEMINI_APP_STEER_FILE` | 空 | 替代 `--steer-file` 指定中途插话信号文件 |
| `GEMINI_APP_RUN_DISABLE_AUTO_RESTART` | `0` | 设为 `1` 禁用慢速与 20h 自动重启 |
| `GEMINI_APP_RUN_ALLOW_FOLDER_MENU` / `GEMINI_APP_RUN_ALLOW_OPEN_PANEL` | `0` | 仅在用户明确允许时开启 |

### 可选扩展说明

本机当前**未安装** `colab-mcp`（Colab GPU 算力扩展）与 `desktop-commander`（本地回环联网网关）。如需了解或部署，请参阅 `~/.local/share/geminidock/docs/` 下的对应文档（`colab-mcp.md`、`network-mcp.md`）。

---

## 6. 兼容性警告（切勿混用 `ninehills/gemini-dock` 语法）

本机运行的是 **`hejingzhouai/geminidock`**（`~/.local/share/geminidock/`），与另一独立项目 `ninehills/gemini-dock` 的接口互不兼容：

- 目录挂载探测 JSON 实际字段为 **`folder_mode`** 与 **`mount_dir`**（不存在 `ninehills/gemini-dock` 的同名字段体系）。
- `--model` 与 MCP `model` 仅接受**单个大小写不敏感子串**（如 `"Neon"`），不支持逗号分隔的回退列表。
- `gemini-app-run` **没有内置 swarm 子命令**，也**没有强制新建对话的 `--new` 标志**；复用池由 `dispatch` 自动调度，多任务并行请按 [parallel-worktree.md](parallel-worktree.md) 使用 Git Worktree + `dispatch(..., background=true)`。
