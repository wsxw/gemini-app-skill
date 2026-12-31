# 故障排查与运维恢复手册（Troubleshooting）

退出码定义核实自 `~/.local/share/geminidock/gemini-app-run`（lines 251–266）。

---

## 1. 全退出码矩阵

| 退出码 | 含义 | 首要动作 |
| :---: | :--- | :--- |
| `0` | 成功（`result.md` 末行 `DONE`） | 读取 `result_path` 并由主代理核对 `git diff` |
| `2` | 参数或文件路径错误 | 检查 `--dir` / `--brief` / `--timeout` / 子命令必填项 |
| `10` | 缺少 macOS 辅助功能权限（TCC） | 见 §2.2「TCC 权限修复」 |
| `11` | `Gemini.app` 未安装、主窗口不可用或锁屏 | 见 §2.3「锁屏与唤醒诊断」 |
| `12` | 无法新建任务或切换至 Task 模式 | 检查 Gemini.app 界面与 `dump`，必要时重启 App |
| `13` | 目录未连接 / 槽位全忙 / 手动关闭 App / 派发超时 | 见 §2.4「目录与槽位故障」 |
| `14` | 写入提示词或发送失败（含 `MAYBE_SENT`） | 见 §2.1「`MAYBE_SENT` 防重发对账」 |
| `15` | `gemini-ax-helper` 编译或执行异常 | 确认 Xcode CLI Tools 已装并重编译（注意升级防覆盖） |
| `16` | 对话提前停止，续跑达上限仍无 `DONE` | 见 §2.5「停顿/确认/追问/超时恢复」 |
| `17` | 停在「需要注意」（等人确认）满 `5m` 超时 | 见 §2.5 |
| `18` | 追问目标会话不健康（忙碌/找不到/被占用） | 改用新 `dispatch`，勿继续追问旧 `conv_id` |
| `19` | 会话侧栏持续失联且 `10m` 无文件活动 | 改用新 `dispatch`，核查目录中已产出内容 |
| `124` | 总等待超时（含活跃自动延时达 `3x` 上限） | 先读已生成 `result.md`，再决定追问续跑或拆小任务 |
| `130` | 收到 `SIGINT` / `SIGTERM` 用户中断 | 确认租约已释放，按需读取中断前进度 |

---

## 2. 专题 Runbook

### 2.1 `MAYBE_SENT`（退出码 `14`）

出现 `MAYBE_SENT` 表示发送按钮可能已点下，但 UI 未及时刷新确认。
- **严禁**换新会话重派或再次续跑，否则同一任务会被投递两次。
- 立即执行：
  1. 用 MCP `status(task_id="<task_id>")` 或 `~/.local/bin/gemini-app-run status --all` 查任务记录。
  2. 检查对应 `<项目>/.gemini-task/<task_id>/result.md` 是否已开始生成或更新。
  3. 用 `~/.local/bin/gemini-app-run conv-activity --conv-id <conv_id>` 看会话是否处于 `in_progress`。
  4. 确认**确实未收到**后再人工决定补发；若已在执行，继续等待即可。

### 2.2 TCC 辅助功能权限（退出码 `10`）

1. 打开 **系统设置 -> 隐私与安全性 -> 辅助功能**（`open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"`）。
2. 确保以下两项均已添加并开启：
   - 发起调用的宿主应用（`Antigravity.app` / `ChatGPT.app` / `Cursor.app` / 终端）
   - `~/.local/share/geminidock/gemini-ax-helper`（`open -R ~/.local/share/geminidock/gemini-ax-helper`）
3. **macOS 27.3+**：系统已支持按应用粒度授权（「系统与 App 保护覆盖」），可仅限定授权给 `Gemini.app`。
4. **重编译或宿主升级后仍报 `10`**：即使开关显示已开启，TCC 签名指纹可能已失效；在列表中选中该项点击左下角 **`-` 删除再 `+` 重新添加**，然后重跑 `~/.local/bin/gemini-app-run check` 验证。

### 2.3 锁屏与免密唤醒（退出码 `11`）

查看任务状态 JSON 或报错中的诊断字段：`screen_locked`、`display_asleep`、`password_required`、`keybag_lock_state`、`grace_remaining_sec`、`screen_saver_running`、`window_unavailable_reason`。
- 若 `screen_locked=true` 且 `password_required=false`（免密熄屏/屏保宽限期内）：`ax_helper` 会自动尝试安全唤醒并解除护盾；检查 `grace_remaining_sec` 后重试。
- 若 `password_required=true`（已硬锁屏）：WindowServer 不暴露主窗口，必须由用户本地解锁屏幕后再派发。
- 长批处理时建议在 Gemini.app「设置 -> 任务」开启保持唤醒，或在接电时另开终端运行 `caffeinate -dimsu`。

### 2.4 目录未连接、多账号、`pool_all_busy` 与手动关闭（退出码 `13`）

- **目录未连接（`folder_mode == "unconnected"`）**：在 Gemini.app「设置 -> 任务 -> 关联的文件夹」添加其父目录（如 `~/work`），然后跑 `resolve-mount --dir <目录> --json` 验证。
- **多账号隔离**：系统自动读 `account_config` 的 `active_user_alias`。如需临时切换/核查，显式设置 `GEMINI_APP_RUN_USER_ALIAS=user2` 后再跑 `check` / `resolve-mount`。
- **`pool_all_busy`**：默认最多重试 `3` 次（每次间隔 `10s`）。等待在跑任务释放槽位，或跑 `~/.local/bin/gemini-app-run prepare-pool --dir <mount_dir> --count 2`。
- **手动关闭了 Gemini.app**：重试期间检测到 App 被关闭会立即中止（防止强行拉起打扰用户）；确认需继续工作时再手动启动或通过 LaunchAgent 后台拉起。

### 2.5 停顿、等确认、追问失败与超时（退出码 `16` / `17` / `18` / `19` / `124`）

- **`16`（续跑耗尽）**：已自动续跑 `2` 次无进展（或累计 `12` 次）仍无 `DONE`。先读已生成的 `result.md` 与 `git diff`，再用 `conv-health` 确认空闲后以模板 C 追问收尾。
- **`17`（需要注意）**：会话停在等人确认卡片满 `5` 分钟。人工打开对应 Gemini.app 对话处理确认卡片，或改为在宿主代理接手。
- **`18`（追问不健康）/ `19`（失联）**：不要继续追问旧 `conv_id`；携带已知上下文直接发起新 `dispatch`。
- **`124`（总超时）**：任务已尝试活跃自动延时（每次 `+30m`，上限 `3x`）。先读取 `result.md` 查看已完成进度，再拆小任务或按 `conv_id` 续跑。

### 2.6 模型切换失败

- 切模型失败时 `ax_helper` 会返回可选模型信息（`available_models` 或报错文本中的模型列表）。
- **禁止**盲目猜名字反复重试；先读报错中列出的可用模型名称（或调 `read-model --json`），核对是否为单个大小写不敏感子串（如 `"Neon"`），若用户指定的名称不在列表内则向用户确认。

### 2.7 中途插话（`--steer-file`）与草稿备份恢复

- **中途插话**：以 CLI 启动任务时传入 `--steer-file /tmp/steer.txt`（或 `GEMINI_APP_STEER_FILE`）。任务运行中写入新指令到该文件，调度进程会自动消费、重命名为 `*.done`、停掉当前回合再发送新指令。
- **草稿备份恢复**：慢速故障自动重启前，若 Gemini.app 输入框含未发送草稿，内容会以 `0600` 权限落盘到：
  `/tmp/gemini-app-run-state/draft-backup-<YYYYMMDD-HHMMSS>-<pid>.txt`（或自定义的 `GEMINI_APP_RUN_STATE_DIR`）。重启后直接读取该文件即可取回草稿。

### 2.8 Worktree 残留清理

若并行任务异常中断导致 worktree 或分支残留：

```bash
git worktree list
git worktree remove --force .gemini-worktrees/<run_id>/<task_id>
git worktree prune
# 确认无未合并重要改动后删除临时分支：
git branch -D gemini-swarm/<run_id>/<task_id>
```

### 2.9 端到端体检（`doctor.sh`）

遇到不明故障时先运行：

```bash
bash ~/.local/share/geminidock/scripts/doctor.sh
```

查看输出中的 `FAIL` / `WARN` 项，按提示逐项修复。

### 2.10 `geminidock` 升级防覆盖保护

升级/重装 `geminidock` 时有两个已知覆盖点：
- **`install.sh`** 会直接覆盖 `~/.local/share/geminidock/ax_helper.swift` 并重编 `gemini-ax-helper`（会丢失本地 `GEMINI_APP_AUTO_HIDE` 等补丁，且重编后可能需按 §2.2 刷新 TCC）。
- **`scripts/setup-agent.sh`** 会直接覆盖 `~/.agents/skills/gemini-app/SKILL.md` 及对应目录内容。

原始文件备份位置：
- `~/.local/share/geminidock/ax_helper.swift.orig.bak`
- `~/.local/share/geminidock/gemini-ax-helper.orig.bak`
- `~/.agents/skills/gemini-app/SKILL.md.orig.bak`

升级前务必先 diff/备份当前定制版本与 `references/` 目录，升级完成后按需重新合入本地补丁并跑 `doctor.sh` 与 `gemini-app-run check`。
