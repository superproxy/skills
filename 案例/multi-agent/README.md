## 多 Agent 模式总览

多 Agent 协作 = **`AGENTS.md` + `agents/roles/` + `agents/workflows/`**（可选 communication / faq / evolution）。**不使用** `harness.yaml` 或「Harness」命名。

| 模式 | 命令 | 角色 | 适用场景 |
|------|------|------|---------|
| 通用多 Agent | `/init-multi-agents` | coordinator / analyst / creator / evaluator | 产品、设计、研究 |
| 开发多 Agent | `/init-dev-multi-agents` | architect / orchestrator / executor / reviewer / devops / retro-optimizer | 代码开发 |
| 文档型（无多 Agent） | `/init-dev-agents` | — | 只要流程 `AGENTS.md` |

相关：

| 能力 | 命令 | 产物 |
|------|------|------|
| Loop 调度 | `/init-loop` | 见 `案例/loop/automations.yaml` |
| 按 yaml 化身角色执行 | `/init-roles` | 见 `案例/roles/` |

---

# Multi-Agent Engineering — 协作初始化

**定位**：配置是骨架（角色 + 流程节点 + 协同）；其他 Skills 是肌肉（节点上怎么做）。入口永远是根目录 **`AGENTS.md`**。

## 流程（通用 / 开发）

使用 `/init-multi-agents` 或 `/init-dev-multi-agents`：

1. 扫描项目与已有 `AGENTS.md` / `agents/`
2. 生成 `agents/roles/`、`agents/workflows/`
3. 写入 / 合并根 **`AGENTS.md`**（角色表 + 工作流表 + 治理 + skill 依赖）
4. 开发模式另按 skill 补 FAQ、best-practices、sync、evolution 等
5. 可选 `agents/communication.yaml`
6. 已存在则 diff 合并，禁止覆盖；**禁止**再写 `harness.yaml`

## 目录结构

```
AGENTS.md                 # 唯一总入口
agents/
├── communication.yaml    # 可选
├── roles/
├── workflows/
├── faq/                  # 开发模式
├── best-practices/
├── sync/
└── evolution/
docs/interaction-changes/
```

## 与仅文档 init / Loop / 执行引擎

| | `init-dev-agents` | 多 Agent init | `init-loop` | `init-roles` |
|--|-------------------|---------------|-------------|--------------|
| 问题 | 开发流程文档？ | 有哪些角色与流程？ | 何时唤醒？ | 如何按 yaml 逐步化身？ |
| 主产物 | `AGENTS.md`（流程向） | `AGENTS.md` + roles + workflows | `automations.yaml` | 执行中 |
