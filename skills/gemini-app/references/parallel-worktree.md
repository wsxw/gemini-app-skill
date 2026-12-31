# Git Worktree 多任务并行委托手册（6 步轻量 Swarm）

由于本机 `hejingzhouai/geminidock` 的 `gemini-app-run` 不内置多任务编排子命令，并行派发多个编码子任务时采用 **Git Worktree 隔离 + 并发 MCP `dispatch(..., background=true)` + 门控原子合并**。

> [!IMPORTANT]
> 仅当子任务之间可静态拆出**互不重叠**的 `owned_paths` 时使用本流程；强耦合改动应留在宿主主代理串行完成。

---

## 第 1 步：静态 DAG 拆分

将目标拆成 2–3 个可并行节点（推荐并发度 **2–3**，避免争抢 `dispatch.lock` 与侧栏）：

每个节点必须显式定义 4 个字段：
- `id`：简短唯一标识（如 `parser-tests`、`cli-docs`）
- `depends_on`：前置节点 ID 列表（必须无环；无依赖填 `[]`）
- `owned_paths`：该节点唯一允许写入的路径集合（**同批并行节点之间必须两两不相交**）
- `verify_cmd`：合入前必跑的节点级验证命令（如 `pytest tests/test_parser.py`）

---

## 第 2 步：预检与预建槽位

先确认仓库根目录（或其父目录）已挂载到 Gemini.app，并确保空闲槽位数 >= 并发数 `N`：

```bash
~/.local/bin/gemini-app-run pool-free --dir <repo> --json
```

- 若 `folder_mode == "unconnected"`：停下引导用户在 Gemini.app「设置 -> 任务 -> 关联的文件夹」添加父目录。
- 若 `free_count < N`：按 `mount_dir` 补充槽位（注意 `MAX_IDLE_CONVS_PER_MOUNT=3` 默认上限，建议 `N <= 3`）：

```bash
~/.local/bin/gemini-app-run prepare-pool --dir <mount_dir> --count <N>
```

---

## 第 3 步：洁净基线检查与创建 Worktree

```bash
# 1. 确认主工作区干净
test -z "$(git status --porcelain)" || { echo "工作区有未提交改动，中止"; exit 1; }

# 2. 记录回滚锚点与运行 ID
ORIG_HEAD=$(git rev-parse HEAD)
RUN_ID=$(date +%Y%m%d-%H%M%S)

# 3. 避免临时任务目录与 worktree 污染 git status
grep -qxF '.gemini-task/' .git/info/exclude 2>/dev/null || echo '.gemini-task/' >> .git/info/exclude
grep -qxF '.gemini-worktrees/' .git/info/exclude 2>/dev/null || echo '.gemini-worktrees/' >> .git/info/exclude

# 4. 为每个 DAG 节点创建独立 worktree 与分支
git worktree add -b "gemini-swarm/${RUN_ID}/<task_id>" ".gemini-worktrees/${RUN_ID}/<task_id>" "$ORIG_HEAD"
```

约束：
- Worktree 固定建在 `<repo>/.gemini-worktrees/<run_id>/<task_id>`（位于 `<repo>` 内，直接继承父目录挂载权限）。
- 分支名固定为 `gemini-swarm/<run_id>/<task_id>`。

---

## 第 4 步：并行异步派发与轮询

对当前所有依赖已满足的就绪节点，并行调用 MCP `dispatch`：

```text
dispatch(
  dir="<repo>/.gemini-worktrees/<run_id>/<task_id>",
  brief_text="<使用 references/brief-templates.md 模板 A，明确限定 owned_paths>",
  timeout_min=20,
  model="Neon",
  background=true
)
```

- 立即记录每个节点返回的 `task_id` 与 `conv_id`；**切勿**在 `status: "running"` 或 `MAYBE_SENT` 时重派。
- 通过 `status(task_id="<task_id>")` 轮询全部活跃节点直到终态。
- **Fail-Fast**：任一上游节点失败（`status != "done"` 或 `result.md` 首行非 `状态: ok`），立即跳过所有依赖它的下游节点，进入清理/汇报分支。

---

## 第 5 步：逐节点范围审计、验证与提交

每个成功返回的节点在合并前必须通过 3 道检查（设 `WT="<repo>/.gemini-worktrees/${RUN_ID}/<task_id>"`）：

```bash
# 1. 范围审计：确认变更文件全部落在 owned_paths 内
git -C "$WT" diff --stat
git -C "$WT" status --short

# 2. 运行节点级验证命令
(cd "$WT" && <verify_cmd>)

# 3. 确认通过后提交节点分支
git -C "$WT" add -A && git -C "$WT" commit -m "gemini(${RUN_ID}): <task_id>"
```

若发现越界改动或验证失败：
- 小问题可用该节点的 `conv_id` 调 `followup`（模板 C）修补并复跑；
- 仍失败则标记该节点失败，**拒绝合入**。

---

## 第 6 步：门控原子合并、回滚与清理

**仅当 DAG 中所有节点均成功并完成第 5 步提交时**，按拓扑顺序在主仓库合并并执行全仓回归：

```bash
# 按拓扑顺序逐分支合并
git merge --no-ff --no-edit "gemini-swarm/${RUN_ID}/<task_id>"

# 全仓回归验证
<full_repo_verify_cmd>
```

**任一合并冲突、节点失败或全仓回归失败时立即原子回滚**：

```bash
git merge --abort 2>/dev/null || true
git reset --hard "$ORIG_HEAD"
git clean -fd -e .gemini-worktrees -e .gemini-task
```

**收尾清理**（确认不再需要查看 worktree 后执行）：

```bash
git worktree remove --force ".gemini-worktrees/${RUN_ID}/<task_id>"
git worktree prune
# 如不再保留节点分支，可删除：
git branch -D "gemini-swarm/${RUN_ID}/<task_id>"
```

若清理时遇到残留目录或锁文件，参阅 [troubleshooting.md](troubleshooting.md) 的 Worktree 清理章节。任务书与结果写法见 [brief-templates.md](brief-templates.md)，底层常量与参数见 [cli-mcp-and-ops.md](cli-mcp-and-ops.md)。
