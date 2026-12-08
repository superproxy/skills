# Skills 仓库说明

本仓库收录一组可复用的 AI Agent 技能（Skills），覆盖项目初始化、多 Agent 协作框架、设计稿转代码、任务排期、技能发现等场景。每个 Skill 以 `SKILL.md` 为主入口，遵循 frontmatter + 正文的结构。

## 仓库结构

```
skills/
├── init-dev-agents/              # 项目开发流程初始化（生成 AGENTS.md）
├── init-dev-multi-agents/        # 代码开发多 Agent（AGENTS.md + roles + workflows）
├── init-multi-agents/            # 通用多 Agent（AGENTS.md + roles + workflows）
├── init-loop/                    # Loop：生成 automations.yaml、调度、tick 转交
├── init-roles/                   # 按 workflow yaml 化身角色 + skill 发现
├── mastergo-magic-skill/         # MasterGo 设计稿 ⇄ 代码（C2D / D2C）
├── task-plan-skill/              # PRD 拆解为任务计划与排期
└── 案例/                         # 可抄到项目的完整实例
    ├── roles/                    # Roles 案例（辩论 workflow + 五角色）
    ├── loop/                     # Loop 自动化案例（automations.yaml）
    ├── kanban/                   # 看板驱动开发循环案例（workflow + 三角色）
    ├── dual-phase/               # 开发多 Agent 双阶段案例
    └── multi-agent/              # 多 Agent 初始化约定说明
```

## Skill 清单

### 一、初始化类（5 个）

| Skill | 命令 | 用途 | 角色 |
|---|---|---|---|
| `init-dev-agents` | `/init-dev-agents` | 仅生成流程向 `AGENTS.md`（无多 Agent 集群） | — |
| `init-multi-agents` | `/init-multi-agents` | 通用多 Agent：`AGENTS.md` + roles + workflows（产品/设计/研究） | coordinator / analyst / creator / evaluator |
| `init-dev-multi-agents` | `/init-dev-multi-agents` | 代码开发多 Agent（6 角色 + triage / 飞轮等） | architect / orchestrator / executor / reviewer / devops / retro-optimizer |
| `init-loop` | `/init-loop` | 生成 `automations.yaml`；选调度；tick 转交（平台叫醒可用 Cursor `/loop`） | — |
| `init-roles` | `/init-roles` | 解析 workflow yaml、化身 `roles/*.md`；步骤内 skill 匹配 | 角色由项目自定义 |

**命令 = skill 全称**：

| 命令 | 产出 |
|------|------|
| `/init-dev-agents` | 流程文档 `AGENTS.md` |
| `/init-multi-agents` | 通用多 Agent（`AGENTS.md` + roles + workflows） |
| `/init-dev-multi-agents` | 开发多 Agent（同上 + triage / 飞轮等） |
| `/init-loop` | `automations.yaml`（见 `案例/loop/`） |
| `/init-roles` | 跑 yaml 工作流（见 `案例/roles/`） |

### 二、设计 / 前端类（1 个）

| Skill | 用途 | 触发词 |
|---|---|---|
| `mastergo-magic-skill` | MasterGo 设计稿转代码（D2C）/ 原型生成（C2D） | MasterGo、设计稿转代码、C2D、D2C、fileId、layer_id |

- **C2D**：页面需求 → HTML → 同步到 MasterGo 设计稿（`mcp__C2d`）
- **D2C**：MasterGo 设计稿 → 代码 + 资源落盘（`mcp__getD2c`）
- 默认产出中保真后台页面，桌面端宽度 1440，主色 `#1677FF`
- D2C 默认 Vue 3 + rem 适配，按模块组件化拆分

### 三、任务管理类（1 个）

| Skill | 用途 | 触发词 |
|---|---|---|
| `task-plan-skill` | PRD / 需求文档 → 里程碑 + WBS + 关键路径 + 风险清单 + 验收标准 | 任务计划、研发排期、WBS、里程碑 |

输出结构：计划概览 → 里程碑 → 任务分解（WBS）→ 关键路径 → 风险与应对 → 验收与发布清单。单任务工作量控制在 0.5~3 人天，DoD 必须可验证。

技能发现已并入 **init-roles**（工作流步骤内或用户问「有什么 skill」时触发）。

## 案例

详见 `案例/README.md`。

### `案例/roles/` — Roles 案例（init-roles）

多角色辩论实例（**不是**自动化）：

- **工作流**：`debate-workflow.yaml`（Collector → Challenger ⇄ Reasoner 循环 → Judge → Optimizer）
- **规则**：`RULES.md`
- **角色**：`roles/`

| 角色 | 职责 |
|---|---|
| Collector | 搜集争议话题，八维度打分筛选 |
| Challenger | 质疑者：找漏洞、红旗信号、异常聚类 |
| Reasoner | 推理者：建立最强解释、证据分级 |
| Judge | 裁判者：比较证据强度、分层结论 |
| Optimizer | 优化者：沉淀方法论、同步角色能力 |

### `案例/loop/` — Loop 自动化案例（init-loop）

调度实例：`automations.yaml`（`schedule` + `bootstrap_prompt` + `execution_prompt`）。改间隔改 schedule；改 tick 正文改 execution_prompt；角色步骤见 `案例/roles/`。

### `案例/kanban/` — 看板驱动开发循环案例（init-loop / init-roles）

看板工作流实例：`agents/kanban-workflow.yaml` + 角色 `agents/roles-kanban/`（planner / executor / reviewer）。步骤链：扫板选卡 → 拉卡实施 → 交接记录 → DoD 审查（不过打回≤2 轮）→ 搬卡写结构化 sync-log → 渲染 `kanban.html` 进度看板（列泳道/阻塞高亮/里程碑进度条），循环至本轮无卡可取。看板文件 `progress.yaml` 即真相源，对应 `init-dev-multi-agents` 的 progress 看板 + `sync/` 交接与日志约定（WIP 限制防过载；blocked 卡必须带 reason）。

### `案例/multi-agent/` — 多 Agent 约定

入口 `AGENTS.md`，无 harness.yaml。Skill：`init-multi-agents` / `init-dev-multi-agents`。

### `案例/dual-phase/` — 开发多 Agent 双阶段案例

完整"前期瀑布 + 后期 Scrum + 渐进式 + TDD + 小步快跑"：

- **工作流**：`agents/dual-phase-workflow.yaml`
- **规则**：`agents/RULES.md`
- **角色**：`agents/roles/`（含 `_template.md`）

| 角色 | 隐喻 | 职责 |
|---|---|---|
| Architect | 总经理（谨慎经营） | 瀑布阶段：范围冻结、风险评估、DoD 把关、演进点清单 |
| Orchestrator | 大将军参谋部 | 阶段切换守门、Scrum 编排、backlog 管理、动态创建角色 |
| Executor | 大将军先锋营 | TDD 红绿重构、YAGNI 约束、小步快跑实施 |
| Reviewer | 大将军监军 | DoD 验收、TDD 测试覆盖检查、多维度审查 |
| DevOps | 大将军后勤辎重 | 演进式部署（灰度/feature flag）、可回滚硬约束 |
| Retro-Optimizer | 大将军军师史官 | Sprint 回顾、strangler fig 评估、角色武器库同步（飞轮核心） |

工作流用 `condition`（`freeze_gate` 含 `GATE_OPEN`）表达瀑布→Scrum 阶段切换，用 `loop`（`back_to: sprint_plan`，退出条件 `backlog_completed`）表达 Scrum 迭代循环，输出保存到 `iterations/{工作流名}-{日期}/`。核心特色是**角色动态创建 + 知识库自形成**：角色文件武器库初始为种子条目，通过 retro-optimizer 飞轮在每个 Sprint 回顾后动态积累。

同一目录下另提供**看板驱动开发循环**示例 `agents/kanban-workflow.yaml`（角色在 `agents/roles-kanban/`）：planner 扫板选卡 → executor 拉卡实施并写交接记录 → reviewer DoD 审查（不通过打回重做，≤2 轮）→ planner 搬卡并写结构化 sync-log → 渲染 `kanban.html` 进度看板（列泳道/阻塞高亮/里程碑进度条），循环直至本轮无卡可取。看板文件 `progress.yaml` 即真相源，对应 `init-dev-harness-agents/todolist.md` 的 P0①进度看板可视化、P0②交接记录自动化、P0③同步日志结构化。详见 `patterns/loop-enginerring/README.md`。

## 核心设计理念

1. **AGENTS.md + roles/workflows 是骨架，Skills 是肌肉**：只定义角色与节点序列，具体步骤由 skill 提供；禁止再维护 harness.yaml
2. **各司其职 + 专属技能**：每个角色有分内工作（必做）与分外工作（交回其他角色），不越权；每个角色有专属技能清单，优先调用 skill
3. **大框架到小要求**：双阶段工作流通过 `main_flow`（主要业务流程，大框架）与 `tech_stack`（主要技术栈，小要求）inputs 实现层次传递
4. **triage-route 路由**：orchestrator 先识别工作类型，再路由到匹配角色；无匹配则创建新角色/工作流
5. **双节奏自我迭代**：小步快跑（每次交互轻量迭代，最小改动）+ 大周期沉淀（每 N 轮深度回顾，提炼模式、升级角色定义）
6. **retro-optimizer 飞轮**：每个 Sprint 回顾后执行角色能力同步检查，动态积累各角色武器库（知识库自形成）
7. **devops 自审视**：每个 Sprint 末主动评估是否需要启停脚本，不等 orchestrator 指令
8. **双向沉淀**：FAQ（负向错误沉淀）+ best-practices（正向经验沉淀）并行维护
9. **已初始化不覆盖，合并增强**：检测到已有配置时按合并策略增强，保留已有能力与历史沉淀，合并前展示 diff
10. **交互记录强制归档**：用户询问与变更记录存放于 `docs/interaction-changes/`，并在 AGENTS.md 中说明位置

## 依赖外部 Skill 链

初始化类 skill 生成的 `AGENTS.md` 中会声明项目开发所需的 skill 链：

```
日常开发：brainstorming → openspec-explore → openspec-propose → writing-plans → subagent-driven-development
调试：systematic-debugging
验证：verification-before-completion
代码审查：requesting-code-review → receiving-code-review
架构优先：codebase-design → writing-plans → subagent-driven-development → requesting-code-review
```

## 使用方式

1. **只要流程文档**：`/init-dev-agents`
2. **通用多 Agent**：`/init-multi-agents`；**代码多 Agent**：`/init-dev-multi-agents`
3. **接入定时**：`/init-loop` → 写好 `automations.yaml` 后，用 Automations 或 Cursor `/loop` 按间隔唤醒
4. **跑一轮工作流**：`/init-roles`（对照 `案例/roles/` 或 `案例/dual-phase/`）
5. **设计协作**：`mastergo-magic-skill`
6. **任务排期**：`task-plan-skill`
