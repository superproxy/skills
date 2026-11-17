---
name: init-multi-agents
description: >-
  Initialize a general-purpose multi-agent collaboration setup—AGENTS.md, roles/,
  workflows/, optional communication.yaml—for product, design, research (non-code).
  Invoke on /init-multi-agents (docs-only: /init-dev-agents; code multi-agent: /init-dev-multi-agents).
---

# Init Multi Agents — 通用多 Agent 协作初始化

## Overview

为项目搭建通用多 Agent 协作：**入口是 `AGENTS.md`**，角色在 `agents/roles/`，流程在 `agents/workflows/`。不生成、不使用 `harness.yaml` 或「Harness」概念。

**核心原则**: 角色按能力域划分，工作流按业务场景编排；节点上的具体做法优先挂已有 skill。

## When to Use

- 新项目需要通用多 Agent 协作
- 产品 / 设计 / 研究等非代码领域
- **`/init-multi-agents`** 触发（与文档型 `/init-dev-agents`、开发型 `/init-dev-multi-agents` 分立）
- 需要定义跨领域角色分工与协作流程

## 流程

收到 **`/init-multi-agents`** 后：

### Step 1: 扫描项目

```
扫描内容：
├── package.json / pom.xml / Cargo.toml → 技术栈
├── src/ / app/ / lib/ → 目录结构
├── agents/ → 现有 roles / workflows
├── AGENTS.md → 是否已有入口
├── .git/
└── docs/
```

已存在则 **不覆盖**，diff 合并增强。

### Step 2: 生成角色定义

创建 `agents/roles/`：

| 角色 | 职责 |
|------|------|
| coordinator | 任务分解、上下文、路由、决策仲裁 |
| analyst | 调研、数据、需求澄清、风险 |
| creator | 内容、设计、文档、原型 |
| evaluator | 质量、一致性、合规 |

每文件含：职责、输入、输出契约。

### Step 3: 生成工作流

创建 `agents/workflows/`：

- `standard-collaboration.yaml` — 分析→创作→评估
- `debate-decision.yaml` — 多方案→批判→裁决
- `research-synthesis.yaml` — 调研综合

类型：顺序 / 并行 / 辩论 / 评审循环。执行时由 **init-roles** 解析（或项目约定的引擎）。

### Step 4: 生成根 `AGENTS.md`（唯一总入口）

在 `AGENTS.md` 写清：项目定位、角色表（指向 `agents/roles/`）、工作流表（指向 `agents/workflows/`）、治理规则、skill 依赖。**不要**再写一份平行的总配置 yaml。

```markdown
# {项目名}

## 项目定位
[一句话]

## Agent 角色
| 角色 | 文件 | 职责 |
|------|------|------|
| coordinator | agents/roles/coordinator.md | … |

## 协作流程
| 工作流 | 文件 |
|--------|------|
| standard-collaboration | agents/workflows/standard-collaboration.yaml |

## 治理规则
### 角色边界 / 通信 / 错误处理 / 决策

## Skill 依赖
| Skill | 用途 |
|---|---|
| init-multi-agents | 本框架初始化 |
| init-roles | 按 workflow yaml 执行 |
| brainstorming | 需求澄清 |
| … | … |
```

### Step 5: 可选通信配置

需要时创建 `agents/communication.yaml`（格式、超时、重试、消息 schema）。默认值可写在 `AGENTS.md` 治理节，文件非必须。

### Step 6: 确认

展示 diff；用户要求时再 commit。询问记录进 `docs/interaction-changes/`，并在 `AGENTS.md` 注明。

## 目录结构

```
AGENTS.md                 # 唯一总入口（角色表 + 工作流表 + 治理）
agents/
├── communication.yaml    # 可选
├── roles/
│   ├── coordinator.md
│   ├── analyst.md
│   ├── creator.md
│   └── evaluator.md
└── workflows/
    ├── standard-collaboration.yaml
    ├── debate-decision.yaml
    └── research-synthesis.yaml
docs/interaction-changes/
```

## 与 init-dev-multi-agents

| 维度 | init-multi-agents | init-dev-multi-agents |
|------|-------------------|------------------------|
| 目标 | 通用多 Agent | 代码开发多 Agent |
| 角色 | coordinator / analyst / creator / evaluator | architect / orchestrator / executor / reviewer / devops / retro-optimizer |
| 触发 | `/init-multi-agents` | `/init-dev-multi-agents` |
| 入口 | **AGENTS.md**（无 harness.yaml） | 同左 |

## 注意事项

- 禁止生成 `harness.yaml`；发现旧文件时迁入 `AGENTS.md` 后提示删除
- 角色单一职责；工作流先覆盖核心场景
- 定时多轮另接 **init-loop**（`automations.yaml`），与本 skill 无关
