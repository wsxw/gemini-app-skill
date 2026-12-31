# gemini-app-skill

> **个人自用版本**：用于把本机 macOS `/Applications/Gemini.app`（Task 模式）当作后台子代理调用的 Agent Skill。

本仓库基于以下两个开源项目综合修改而来，仅包含 **Skill 文档与工作流规程**（不包含底层运行时二进制或源码）：

- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock)：底层运行时基准（Python CLI / 零依赖并发 stdio MCP、`wait_seconds=145` 防 3 分钟超时优雅转 `running`、内置五段式 Quality Gate 机检、macOS 锁屏/多账号/草稿保护等稳定性机制）。
- [ninehills/gemini-dock](https://github.com/ninehills/gemini-dock)：参考了其 Progressive Disclosure（渐进式披露）Skill 目录结构、`MAYBE_SENT` 等安全红线、Git Worktree 并行隔离与验绿原子合并思路，以及后台自动隐藏窗口的理念。

> **兼容性说明**：本 Skill 严格面向本机安装的 **`hejingzhouai/geminidock`** 运行时（目录探测返回 `folder_mode` / `mount_dir`、模型参数仅接受单个子串、无内置 swarm 子命令或 `--new` 标志）。请勿混用 `ninehills/gemini-dock` 独有的不兼容参数。

## 目录结构

```text
skills/gemini-app/
├── SKILL.md                          # 主索引：路由、预检、分级模型与任务书、LRO 主流程、安全红线
└── references/
    ├── brief-templates.md            # 模板 A（编码五段式质检）/ 模板 B（轻量调研）/ 模板 C（追问）与源码级避坑清单
    ├── cli-mcp-and-ops.md            # 3 工具 MCP Schema、全量 CLI 子命令、运行时常量、LaunchAgent 与 AUTO_HIDE 运维
    ├── parallel-worktree.md          # 6 步 Git Worktree 并行委托、范围审计与门控原子合并/回滚手册
    └── troubleshooting.md            # 全退出码矩阵（0, 2, 10–19, 124, 130）、TCC/锁屏/MAYBE_SENT/升级防覆盖指南
```

## 相对原版的主要改进

1. **Progressive Disclosure 分层**：将原版 47 行单文件拆为精炼主 `SKILL.md` + 4 份按需 `references/`，节省常驻上下文。
2. **能力感知路由（Capability-Aware Routing）**：明确适合派给 Gemini.app 的任务（局部修改、单测、仓内阅读、`google:search` / `google:browse`）与默认留在主代理的任务（跨模块架构、高思考强度排障、宿主机 `git push` / `npm install` / `pip` / `gh` / `ssh`）。
3. **分级激活内置 Quality Gate**：编码/重构/测试/调试任务书默认嵌入精确 ASCII `状态: ok|partial|blocked` 与独立 `## 验收标准`，自动触发 `hejingzhouai/geminidock` 内置的五段式机检与最多 2 轮自动追问；纯调研/阅读任务使用轻量模板避免误拦截。
4. **分级默认模型映射**：编码/重构/测试/调试默认传 `model="Neon"`（单子串匹配），纯调研/阅读留空沿用当前 UI 模型，用户显式指定优先。
5. **补齐预检、隐藏命令与安全红线**：优先走 `gemini-app` MCP，派前用毫秒级只读 `pool-free --json` 预检、追问前用 `conv-health --json` 检查；补充 `conv-activity`、`read-model`、`rename-conv`、`--steer-file`、`doctor.sh` 与全部退出码排障；明确 `MAYBE_SENT`（退出码 `14`）与 `status: "running"` 严禁重派。
6. **规程层多任务并行**：在 [references/parallel-worktree.md](./skills/gemini-app/references/parallel-worktree.md) 中沉淀 2–3 路 Git Worktree 隔离并行委托、`owned_paths` 互斥审计、全绿拓扑 `merge --no-ff` 与失败回滚流程。
7. **静默常驻运维说明**：记录配套的登录静默 LaunchAgent（`RunAtLoad=true`、`KeepAlive=false`）与可选本地 `GEMINI_APP_AUTO_HIDE` 补丁说明（需自行合入 `ax_helper.swift`，原版上游未内置）。

---

## 1. 前置条件（环境与底层依赖）

### 1.1 系统与应用要求

- **硬件与系统**：Apple Silicon（`arm64`）Mac，**macOS 15+**，并已安装 Xcode Command Line Tools（用于编译原生 `gemini-ax-helper`）。
- **Gemini 桌面端**：已安装 `/Applications/Gemini.app`，且已登录并开通 **Task 模式**。

### 1.2 安装 `hejingzhouai/geminidock` 运行时

本仓库不包含运行时代码，请先安装底层运行时（将在 `~/.local/share/geminidock/` 部署 `gemini-app-run`、`mcp_server.py` 与 `gemini-ax-helper`，并在 `~/.local/bin/` 建立软链）：

```bash
git clone https://github.com/hejingzhouai/geminidock.git
cd geminidock
bash install.sh --add-path
bash scripts/setup-agent.sh --agent antigravity
```

> 若使用其他宿主（如 Codex / Claude Code），可先完成 `bash install.sh --add-path`，再按第 2 节为对应宿主挂载本仓库 Skill 与 MCP。

---

## 2. 安装本 Skill（推荐软链，兼容多宿主）

克隆本仓库后，推荐使用**软链（symlink）**挂载，既方便 `git pull` 更新，也能在重跑 `geminidock` 安装脚本时降低被静默覆盖的风险：

```bash
git clone https://github.com/wsxw/gemini-app-skill.git
```

> **重要警告（防递归套娃）**：**严禁**将本 Skill 复制或软链到 `~/.gemini/config/skills/`！该目录会被 `/Applications/Gemini.app` 自身读取，一旦放入会导致 Gemini.app 读到本 Skill 后递归调用自己。

### 2.1 Antigravity / Codex（共享 `~/.agents/skills/`）

如果此前执行过 `geminidock` 的 `scripts/setup-agent.sh`，`~/.agents/skills/gemini-app` 下可能已经存在原版默认目录。**请先备份/移走原目录，再建立软链**：

```bash
mkdir -p ~/.agents/skills

# 若已有原版目录（非软链），先备份移走
if [ -d ~/.agents/skills/gemini-app ] && [ ! -L ~/.agents/skills/gemini-app ]; then
  mv ~/.agents/skills/gemini-app ~/.agents/skills/gemini-app.orig.bak
fi

ln -sfn "$PWD/gemini-app-skill/skills/gemini-app" ~/.agents/skills/gemini-app
```

- **Antigravity**：上述软链生效后即可发现 `/gemini-app`，MCP 已由 `setup-agent.sh --agent antigravity` 写入配置。
- **Codex**：自动发现 `~/.agents/skills/gemini-app`；如需在 Codex 中直连 MCP，将 `python3 "$HOME/.local/share/geminidock/mcp_server.py"` 注册为名为 `gemini-app` 的 stdio MCP Server 即可。

### 2.2 Claude Code

为 Claude Code 创建独立技能软链，并用 `claude mcp add` 注册 `mcp_server.py`：

```bash
mkdir -p ~/.claude/skills
ln -sfn "$PWD/gemini-app-skill/skills/gemini-app" ~/.claude/skills/gemini-app

claude mcp add gemini-app -- python3 "$HOME/.local/share/geminidock/mcp_server.py"
```

### 2.3 Herdr 里的 `agy`

在 Herdr 中运行 `agy` 时，会自动共享 **`~/.agents/skills/gemini-app`** 与 **`~/.gemini/config/mcp_config.json`**，无需重复安装 Skill 或二次注册 MCP。只需确认**外层宿主应用（Herdr 或承载它的终端）**已获得 macOS 辅助功能（TCC）权限（见第 3 节第 1 步）。

---

## 3. 首次初始化与验证（4 步走）

安装完成后，按顺序完成以下 4 步即可进入日常零弹窗后台派活状态。

### 第 1 步：配置 macOS 辅助功能（TCC）权限

1. 在 Finder 中定位 `gemini-ax-helper`，并直达系统设置面板：

   ```bash
   open -R ~/.local/share/geminidock/gemini-ax-helper
   open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"
   ```

2. 在 **系统设置 -> 隐私与安全性 -> 辅助功能** 中，确保以下两项均已添加并打开开关：
   - **发起调用的宿主应用**（如 `Antigravity.app`、`Cursor.app`、Herdr 或终端应用）
   - **`~/.local/share/geminidock/gemini-ax-helper`**
3. **macOS 27.3+ 说明**：系统已支持按应用粒度授权（「系统与 App 保护覆盖」），可将辅助功能权限限定仅作用于 `Gemini.app`。
4. **升级/重编后刷新技巧**：宿主应用更新或重跑 `install.sh` 重新编译 `gemini-ax-helper` 后，即使列表里开关仍显示开启，底层签名指纹也可能已失效并报退出码 `10`。此时请选中该项，点击左下角 **`-` 删除，再点击 `+` 重新添加**。

### 第 2 步：在 Gemini.app 关联顶层父目录并核验

1. 打开 `/Applications/Gemini.app`，进入 **「设置 -> 任务 -> 关联的文件夹」**，添加你的代码顶层父目录（例如 `~/work`、`~/Projects` 或 `~/Documents/Code`）。挂载顶层父目录后，其下所有子项目与 Git Worktree 都会自动继承访问权限。
2. 用只读命令核验目标项目目录的挂载状态：

   ```bash
   ~/.local/bin/gemini-app-run resolve-mount --dir ~/work/your-repo --json
   ```

   确认返回 JSON 中的 `folder_mode` 为 **`exact`** 或 **`parent`**（而非 `unconnected`），并记下 `mount_dir`。

### 第 3 步：预建后台复用槽位

针对已关联的父目录预先初始化 2 个后台空闲槽位（单挂载目录默认上限 `MAX_IDLE_CONVS_PER_MOUNT=3`）：

```bash
~/.local/bin/gemini-app-run prepare-pool --dir ~/work --count 2
```

随后用只读命令核验池状态：

```bash
~/.local/bin/gemini-app-run pool-free --dir ~/work/your-repo --json
~/.local/bin/gemini-app-run pool-status
```

确认 `pool-free --json` 退出码为 `0` 且 `free_count >= 1`。

> **为什么要提前预热复用槽位？**
> 每次新建 Task 并绑定目录都需要交互式选择文件夹。提前通过 `prepare-pool` 建好挂在顶层父目录上的空闲会话后，日常派活时 `dispatch` 直接从 `conv_pool.json` 复用已有槽位，全程 **0 弹窗、0 系统文件选择框、0 闪窗抢焦点**。

### 第 4 步：端到端健康检查

运行 CLI 自检与全量体检脚本：

```bash
~/.local/bin/gemini-app-run check
bash ~/.local/share/geminidock/scripts/doctor.sh
```

确认两项检查均无 `FAIL` 即可开始日常使用。

---

## 4. 日常使用指南与典型示例

### 4.1 能力感知路由与通道分工

- **能力感知路由**：
  - **适合派给 Gemini.app**：边界清晰的局部功能开发、小规模重构与 Bug 修复、补齐单元测试/类型标注/文档、仓内代码阅读与日志梳理，以及需要内置 `google:search` / `google:browse` 的公开资料调研。
  - **默认留在宿主主代理**：跨多模块架构设计、需要 High / XHigh 思考强度的深度排障、涉及宿主机联网/钥匙串鉴权的命令（`git push`、`npm install`、`pip`、`gh`、`ssh`），以及强上下文连续性的主线开发。
- **MCP 优先，CLI 辅助**：
  - **任务生命周期走 `gemini-app` MCP**：`dispatch`（`wait_seconds` 默认 `145`、上限 `165`，超时不杀进程并平滑返回 `status: "running"`）、`followup`、`status`。
  - **派前预检与运维走 CLI**：`pool-free --json`、`conv-health --json`、`prepare-pool`、`pool-status`、`resolve-mount`、`check` 等均走 `~/.local/bin/gemini-app-run`。

### 4.2 典型调用示例（可直接照抄）

#### (a) 局部编码 / 补单元测试（默认 `model="Neon"` + 五段式 Quality Gate）

适用于改代码、修 Bug、补单测。Skill 会自动使用**模板 A**（含精确 ASCII `状态: ok|partial|blocked`、独立 `## 验收标准` 与末行 `DONE`），触发 `geminidock` 内置五段式机检与最多 2 轮自动追问，并默认传 `model="Neon"`：

```text
/gemini-app 请帮我给 src/parser.py 补齐边界条件单元测试，改动仅限 tests/test_parser.py，不要修改业务源码，跑完 pytest 并在验证段写出通过数和退出码。
```

#### (b) 纯调研 / 仓内代码阅读（省略 `model` + 轻量格式）

适用于只读分析、源码梳理、公开资料查证。Skill 会自动省略 `model`（沿用当前 UI 模型或 `GEMINI_APP_DEFAULT_MODEL`）并改用**模板 B**（不含 `状态: ok|partial|blocked`），避免无谓质检追问：

```text
/gemini-app 只读调研：梳理本仓库认证中间件从请求进入、Token 校验到上下文注入的完整调用链，给出核心结论、文件路径与行号证据，不要修改任何代码。
```

#### (c) 同会话追问 `followup`（含 `conv-health` 与 2 小时保留期）

任务完成后，会话默认为原主人保留 **2 小时（`RESERVE_SECONDS=7200`）**，期间可在同一对话上下文继续追问补改。追问前 Skill 会先调用 `conv-health --conv-id <conv_id> --json` 核查：健康且空闲则走 MCP `followup`（模板 C）；若返回退出码 `18` / `19` 或已超 2 小时保留期，则自动改走新 `dispatch`：

```text
/gemini-app 基于刚才那个会话（conv_id）继续追问：test_parser.py 里空字符串输入的断言少测了含前导空格的情况，请补充该用例并重跑 pytest。
```

#### (d) 2–3 路并行 Git Worktree 委托

当有 2–3 个文件路径互不重叠的独立子任务时，可按 [references/parallel-worktree.md](./skills/gemini-app/references/parallel-worktree.md) 的 6 步流程并行派发：

1. **静态 DAG 拆分**：为每个节点明确 `id`、`depends_on`、两两不相交的 `owned_paths` 与 `verify_cmd`。
2. **槽位预检**：`pool-free` 确认挂载，并用 `prepare-pool` 确保空闲槽位 `>=` 并发数（推荐 `2–3`）。
3. **洁净基线建 Worktree**：确认主工作区干净，记录 `ORIG_HEAD`，在 `.gemini-worktrees/<run_id>/<task_id>` 创建独立分支 `gemini-swarm/<run_id>/<task_id>`。
4. **并行异步派发**：各节点并行调 MCP `dispatch(..., background=true)`，用 `status(task_id)` 轮询；上游失败即 fail-fast 跳过下游。
5. **逐节点审计与提交**：在各 Worktree 内核对 `git diff --stat`（严防越界）、运行 `verify_cmd`，通过后提交节点分支。
6. **门控原子合并与回滚**：仅当全部节点通过时按拓扑顺序 `git merge --no-ff` 并跑全仓回归；任一失败立即 `git reset --hard "$ORIG_HEAD"` 回滚并清理 Worktree。

自然语言调用示例：

```text
/gemini-app 请用 Git Worktree 2 路并行处理：
1) 任务 parser-tests：仅允许修改 tests/test_parser.py，补全解析器单测，验证命令 pytest tests/test_parser.py；
2) 任务 cli-docs：仅允许修改 docs/cli.md，补充命令行参数说明，验证命令 bash scripts/check-docs.sh。
两边都通过后做范围审计再合并回主分支。
```

### 4.3 常用 `gemini-app-run` CLI 速查

```bash
# 只读毫秒级查目标目录是否有空闲复用槽位（有空闲退 0，无空闲退 1）
~/.local/bin/gemini-app-run pool-free --dir ~/work/your-repo --json

# 为已挂载的父目录预建 2 个后台空闲槽位
~/.local/bin/gemini-app-run prepare-pool --dir ~/work --count 2

# 查看 conv_pool.json 中全部槽位状态、PID 与轮数
~/.local/bin/gemini-app-run pool-status

# 只读解析最深已连接父目录与 folder_mode（exact / parent / unconnected）
~/.local/bin/gemini-app-run resolve-mount --dir ~/work/your-repo --json

# 追问前检查指定会话是否健康且空闲
~/.local/bin/gemini-app-run conv-health --conv-id <conv_id> --json

# 查看排队、运行中及全部历史任务记录
~/.local/bin/gemini-app-run status --all

# 检查 TCC 权限、Gemini.app 状态、账号、已连接目录与屏幕锁态
~/.local/bin/gemini-app-run check

# 只读探测当前 UI 模型档位是否 AX 可读
~/.local/bin/gemini-app-run read-model --json

# 给侧栏会话改名（最长 28 字；依赖可见 AXSheet）
~/.local/bin/gemini-app-run rename-conv --conv-id <conv_id> --title "parser-unit-tests"
```

---

## 5. 进阶静默体验（可选）

### 5.1 登录静默常驻 LaunchAgent

为了让 `/Applications/Gemini.app` 开机登录后自动在后台隐藏就绪、不抢前台焦点，可创建 `~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.geminidock.keep-gemini-hidden</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/bin/open</string>
    <string>-g</string>
    <string>-j</string>
    <string>-a</string>
    <string>/Applications/Gemini.app</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <false/>
</dict>
</plist>
```

校验与加载管理命令：

```bash
# 校验 plist 语法
plutil -lint ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist

# 卸载旧实例（若已加载）
launchctl bootout "gui/$(id -u)" ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist 2>/dev/null || true

# 加载并立即生效
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.geminidock.keep-gemini-hidden.plist

# 查看 LaunchAgent 状态
launchctl print "gui/$(id -u)/com.geminidock.keep-gemini-hidden"
```

> **使用细节**：
> - **`KeepAlive` 必须设为 `false`**：这样在你手动按 `⌘Q` 退出 Gemini.app，或运行时触发 20 小时预防性重启（`APP_MAX_UPTIME_SEC=72000`）时，LaunchAgent 不会强行反复拉起与之对抗。
> - **日常收起窗口请用 `⌘H`（隐藏），不要用 `⌘Q` 或 `⌘W`**：`⌘Q` 会直接退出进程，`⌘W` 会关闭主窗口导致 AX 树无法找到主窗口（退出码 `11`）；`⌘H` 隐藏应用后后台 AX 调度仍可正常工作。

### 5.2 可选本地 `GEMINI_APP_AUTO_HIDE` 补丁说明

> **注意**：`GEMINI_APP_AUTO_HIDE` 是**需要自行合入 `~/.local/share/geminidock/ax_helper.swift` 并重新编译的本地补丁，原版上游 `hejingzhouai/geminidock` 未内置**。

合入该补丁后，`ax_helper` 会在 `prepare-pool-slot`、`dispatch`、`continue-conv`、`stop-conv`/`click-stop` 前按环境变量自动隐藏窗口（刻意跳过 `rename-conv` 与只读探测）：

| `GEMINI_APP_AUTO_HIDE` 取值 | 行为 |
| :--- | :--- |
| `1`（默认） | `hide-and-minimize`：先隐藏应用消除动画，再最小化主窗口 |
| `hide-only` | 仅隐藏应用，不最小化主窗口 |
| `0` / `false` / `no` / `off` | 关闭自动隐藏 |

---

## 6. 常见问题速查与更新维护

### 6.1 常见退出码速查表

完整退出码矩阵与专题 Runbook 见 [references/troubleshooting.md](./skills/gemini-app/references/troubleshooting.md)。

| 退出码 | 常见原因 | 推荐处理动作 |
| :---: | :--- | :--- |
| `10` | 缺少 macOS 辅助功能（TCC）权限或签名失效 | 在「辅助功能」核对宿主应用与 `gemini-ax-helper`；升级/重编后选中点 `-` 删除再 `+` 重加，然后跑 `gemini-app-run check` |
| `11` | `Gemini.app` 未启动、主窗口被 `⌘W` 关闭或系统硬锁屏 | 启动/恢复主窗口（平时用 `⌘H`）；硬锁屏需本地解锁，长批处理可配合 `caffeinate -dimsu` |
| `13` | 目录未连接、`pool_all_busy`、手动关闭 App 或派发超时 | 用 `resolve-mount` 核查父目录挂载；槽位全忙时等待释放或跑 `prepare-pool --count 2` |
| `14` | 写入或发送失败（含 **`MAYBE_SENT`**） | **严禁重派或续跑**！先用 `status(task_id)`、`result_path` 与 `conv-activity --conv-id <id>` 对账，确认未收到后再人工决定 |
| `16` / `17` / `124` | `16` 续跑耗尽无 `DONE`；`17` 停在「需要注意」满 `5m`；`124` 总超时（含活跃延时达 `3x` 上限） | 先读已生成的 `result.md` 与 `git diff`；`17` 需人工打开对话处理确认卡片；`16`/`124` 视情况用 `conv-health` 检查后追问或拆小任务 |
| `18` / `19` | `18` 追问目标会话不健康/忙碌/找不到；`19` 会话侧栏失联且 `10m` 无文件活动 | **不要**继续追问旧 `conv_id`，携带已有上下文改发起新的 `dispatch` |

### 6.2 升级 `geminidock` 时的防覆盖维护

升级或重装上游 `hejingzhouai/geminidock` 时，有两个脚本会覆盖已有文件：

- **`scripts/setup-agent.sh`**：会直接覆盖 `~/.agents/skills/gemini-app/SKILL.md` 及对应目录内容。
  - **保护方式**：使用第 2 节的软链方案，并在升级上游前确认软链指向或先备份 `~/.agents/skills/gemini-app.orig.bak`；若被覆盖，重新执行 `ln -sfn` 指向本仓库即可。
- **`install.sh`**：会直接覆盖 `~/.local/share/geminidock/ax_helper.swift` 并重编 `gemini-ax-helper`。
  - **保护方式**：若本地合入了 `GEMINI_APP_AUTO_HIDE` 等补丁，升级前先备份 `ax_helper.swift`（如 `.orig.bak`），升级后重新合入并编译；重编后如遇退出码 `10`，按第 3 节第 1 步在 TCC 中 `-` 删 `+` 重加，最后跑 `doctor.sh` 与 `gemini-app-run check` 验收。

### 6.3 仓库文档索引

- 开源协议：[LICENSE](./LICENSE)
- 主 Skill 入口：[skills/gemini-app/SKILL.md](./skills/gemini-app/SKILL.md)
- 任务书模板与质检避坑：[skills/gemini-app/references/brief-templates.md](./skills/gemini-app/references/brief-templates.md)
- MCP Schema、全量 CLI 与运维常量：[skills/gemini-app/references/cli-mcp-and-ops.md](./skills/gemini-app/references/cli-mcp-and-ops.md)
- Git Worktree 多任务并行委托手册：[skills/gemini-app/references/parallel-worktree.md](./skills/gemini-app/references/parallel-worktree.md)
- 全退出码与故障排查手册：[skills/gemini-app/references/troubleshooting.md](./skills/gemini-app/references/troubleshooting.md)

---

## 开源协议

[MIT License](./LICENSE) — 感谢 [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) 与 [ninehills/gemini-dock](https://github.com/ninehills/gemini-dock) 两个优秀的开源项目。
