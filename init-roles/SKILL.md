---
name: init-roles
description: >-
  Multi-role workflow engine (project *-workflow.yaml + roles/*.md) and skill discovery.
  Invoke on /init-roles (or after init-loop tick). Not AGENTS.md scaffolding.
---

# Init Roles — 多角色工作流 + 角色可用 Skill

## Overview

**触发**：`/init-roles`（或 `init-loop` tick 的 `execution_prompt` 转交）。

**本 skill 统一两件事**（运行时引擎，不是生成 `AGENTS.md` 的脚手架）：

1. **工作流执行**：按 YAML 逐步化身 `roles/*.md`，不处理 Loop 定时（见 **init-loop**）。
2. **Skill 发现**：角色步骤需要外部能力，或用户问「有没有能做 X 的技能」时，从此 skill 的清单匹配并 `Read` 对应 skill。

**核心原则**：引擎只负责解析、拓扑、执行、保存；角色人格来自项目 `roles/`；可挂载 skill 来自下列清单或项目 `RULES.md` / `AGENTS.md` 声明。

## When to Use

- **`/init-roles`**：跑一整轮多角色流程（`depends_on`、`condition`、步骤 `loop:`）
- 同拓扑层 **Subagent 并行**
- 某步任务超出角色 md 能力边界，需推荐/加载仓库 skill
- 「有哪些技能」「能不能用 skill 做 X」

---

## 执行流程（工作流引擎）

### Step 1: 解析工作流

定位 workflow 文件（按序，取第一个存在的；或 `AGENTS.md` / `RULES.md` / 用户指定路径）：

1. `AGENTS.md` 工作流表里当前条目的文件路径
2. `agents/debate-workflow.yaml` / `.agents/debate-workflow.yaml`（Roles 辩论案例）
3. `agents/dual-phase-workflow.yaml` / `.agents/…`（双阶段案例）
4. `agents/workflows/*.yaml` 中用户点名的那一个
5. 任意 `*workflow*.yaml`（项目约定）

读取后提取 `steps`、`depends_on`、`loop`、`concurrency`。**不要**写死只能跑 `debate-workflow.yaml`。
### Step 2: 收集输入

处理 `required` / `default`。

### Step 3: 构建执行顺序

`depends_on` 拓扑分层；同层可并行。

### Step 4: 执行步骤

**Subagent（同层并行）**：`concurrency > 1` 时，每步单独派发，只注入 `roles/{role}.md` + `task` + `{{变量}}`。

**逐步执行**：

1. `Read` `roles/{role}.md`，化身角色
2. 替换 `{{变量}}`；若 `RULES.md` 或角色武器库指定 skill → 先加载该 skill 再输出
3. 评估 `condition`
4. 输出写入 `output` 变量
5. 步骤 `loop:` → 主会话内跳回 `back_to`（≤ `max_iterations`）

若步骤内无法实现且用户未指定 skill → 走 **§ Skill 发现**，匹配后加载继续，并把选用 skill 记入武器库（按 `RULES.md`）。

### Step 5: 保存结果

```
debates/{工作流名称}-{日期}/
├── steps/
├── summary.md
└── metadata.json
```

### Step 6: 同步检查

按 `RULES.md`：角色武器库、skill 沉淀、inquiry-log。

### 角色文件规范

见 `案例/roles/roles/`（frontmatter + 方法论武器库）。

### 重要规则

- 每步必须化身角色，禁止无角色通用回复
- 严格拓扑层顺序；步骤 `loop:` 不用 Subagent 替代主会话循环
- 工作流与角色由项目自定义

### 示例工作流

`案例/roles/` — Collector → Challenger ⇄ Reasoner → Judge → Optimizer。

---

## Skill 发现（角色外挂能力）

**步骤**：理解任务 → 下表匹配 → 说明原因与用法 → 用户确认或角色步骤需要时 `Read` 该 skill。

### 前端

| 技能 | 用途 | 触发词 |
|------|------|--------|
| `stitch-prototype-skill` | 文本生成 UI 原型 | stitch、原型图、界面生成 |
| `mastergo-magic-skill` | MasterGo 设计稿 ⇄ 代码 | MasterGo、C2D、D2C |
| `drawio-skill` | 架构图、流程图、ER、UML | 画图、架构图、可视化 |
| `mermaid-sequence-from-flow` | 流程转 Mermaid 序列图 | 序列图、时序图 |

### 后端

| 技能 | 用途 | 触发词 |
|------|------|--------|
| `restful-api-design-skill` | RESTful API 设计 | API 设计、OpenAPI |
| `task-plan-skill` | PRD → WBS / 排期 | 任务计划、WBS |
| `drawio-skill` | 服务/架构图 | 架构图、ER 图 |

### 设计 / 产品

| 技能 | 用途 | 触发词 |
|------|------|--------|
| `prd-to-mastergo-interaction-skill` | PRD → MasterGo 交互 | PRD 转原型 |
| `usecase-prd-skill` | 用例维度 PRD | PRD、用例 |
| `weekly-report-skill` | 周报/月报 | 周报、汇报 |

### 通用

| 技能 | 用途 | 触发词 |
|------|------|--------|
| `personnel-recruitment` | 招聘/JD/面试设计 | 招聘、JD |
| `hardware-agent-prompt-skill` | 硬件智能体提示词 | IoT、设备人格 |
| `elon-musk-perspective` | 第一性原理分析 | 马斯克视角 |
| `init-roles` | 多角色工作流 + 本清单 | 跑辩论、找技能、有哪些 skill |

**匹配策略**：关键词 → 语义 → 角色域 → 多 skill 组合。

本仓库 `README.md` 另有 **init-*** / **task-plan-skill** 等清单；全库扫描用 `Glob **/SKILL.md` 补全未列项。

---

## 与 init-loop 的分工

| Skill | 职责 |
|---|---|
| **init-roles**（本文件） | workflow + `roles/` + 步骤内 skill 发现 |
| **init-loop** | Loop init（生成 `automations.yaml`）、调度、tick 读 `execution_prompt` 后**转交**本 skill |