# 案例 · 看板驱动开发循环（Kanban）

本目录是 [init-loop](../../../init-loop/)（`/init-loop` 调度引擎）与 [init-roles](../../../init-roles/)（workflow yaml 化身执行）的完整示例：一份工作流 YAML + 一组角色文件，schema 与 `案例/roles/debate-workflow.yaml` 逐字段一致，可被同一引擎直接解析执行。

| 项 | 内容 |
|---|---|
| 工作流 | `agents/kanban-workflow.yaml` |
| 角色 | `agents/roles-kanban/`（planner / executor / reviewer） |
| 用途 | 看板（`progress.yaml` 真相源）驱动的开发循环：扫板选卡 → 实施 → 交接 → DoD 审查 → 搬卡 → 渲染看板 |
| 对应约定 | `init-dev-multi-agents`：`progress.yaml` 全局进度看板 + `sync/`（handoffs 交接记录、sync-log 结构化日志） |

步骤链：`board_scan → pick_next → implement → handoff → do_review（不过打回≤2 轮）→ board_update → render_board →（循环回 board_scan，≤20 轮，本轮无卡可取即终止）`

三条铁律：看板文件即真相源；WIP 限制防过载（默认 3）；blocked 卡必须带 reason。

## 如何运行

把示例的 `agents/` 目录（工作流 YAML + 对应角色目录）放入项目后按 `init-loop` 的方式接入 `automations.yaml`（或 `/init-loop` 生成），引擎按 `depends_on` 拓扑排序执行步骤、处理 `condition`/`loop`、保存输出。角色文件经 `agents_dir: "agents/roles-kanban"` 指定；若执行引擎按约定固定读取 `agents/roles/`，先将本目录三个角色文件复制/软链到 `agents/roles/`。
