---
name: init-loop
description: >-
  Design and operate agent loops—init via loop-engineering CLI or multi-role workflow
  patterns, scaffold automations.yaml as the schedule truth source, pick scheduler
  backend (Automations, subscription timer, Actions; shell only when needed), run each
  tick via execution_prompt / LOOP.md; hand off workflow to init-roles. Invoke on /init-loop.
  Not a multi-agent scaffold (/init-multi-agents / /init-dev-multi-agents).
---

# Init Loop — Loop 闭环（初始化 + 调度 + Tick 转交）

## Loop 是什么

**Loop = 循环执行的全过程**，不是单纯的定时器：

```
唤醒 → 读 automations.yaml / 状态 → 执行本轮 Skills/工作流 → 验证分级 → 写回状态/日志 → 下一轮
```

| 层次 | 职责 | 典型产物 |
|------|------|----------|
| **调度真相源** | 何时醒、醒后薄正文 | **`automations.yaml`**（本 skill 初始化生成） |
| **调度机制** | 实际叫醒 agent | Automations、`/loop`、GitHub Actions、（可选）shell 哨兵 |
| **正文** | 醒后做什么 | `execution_prompt` → `LOOP.md` / pattern skills / `debate-workflow.yaml` |
| **记忆** | 跨轮连续 | `STATE.md`、`loop-run-log.md`、产出目录 |
| **执行引擎** | 多角色 YAML | **init-roles**（与调度分离） |

**分工**：本 skill 负责 **选型、初始化（含生成 automations.yaml）、调度、每 tick 薄编排**；**init-roles** 负责多角色 workflow 逐步执行。步骤内 YAML `loop:` 字段属 role 引擎，不在此重复。

## When to Use

- **`/init-loop`**：为项目接入 / 改造 Loop（生成 `automations.yaml`、选调度后端）
- 已有调度被唤醒（Cursor `/loop` tick、Automation、shell 哨兵）→ 读 `execution_prompt` 后转交
- 需要选择 **不用 shell** 的调度方式，或 **用 loop-engineering 开源 CLI 脚手架**

## 第一步：识别项目 Loop 形态

扫描项目根与常见 agent 目录（`.agents/`、`agents/`）（存在即已初始化，**不覆盖**，只 diff 补缺）：

| 信号文件 | 形态 |
|----------|------|
| `automations.yaml`（见下方落盘路径） | 调度已接线；tick 以其中 `execution_prompt` 为准 |
| `LOOP.md` + `STATE.md` | [loop-engineering](https://github.com/cobusgreyling/loop-engineering) 运维型 Loop |
| `debate-workflow.yaml` + `roles/` | **多角色工作流**（init-roles；+ 可选 `STATE.md`） |
| 皆无 | 进入 **§ 初始化** |

**`automations.yaml` 落盘路径（按优先级取第一个已有父目录，否则创建默认）**：

1. `.agents/automations.yaml`（默认）
2. `agents/automations.yaml`（若项目已用 `agents/` 放 workflow）
3. 仓库根 `automations.yaml`
4. `.cursor/automations.yaml`（仅当用户明确要求 Cursor 专用路径）

---

## 初始化

**不论走 A 还是 B，初始化结束时必须有一份 `automations.yaml`**（缺则按模板生成；已有则展示 diff、只补缺字段，不覆盖用户正文）。

模板：本 skill 目录 `templates/automations.yaml`。

生成时替换占位：

| 字段 | 规则 |
|------|------|
| `id` / `name` / `platform.match_name` | 与用户用途一致的短名；多 loop 用不同 id |
| `schedule.rrule` / `status` | 询问或默认 `FREQ=HOURLY;INTERVAL=1` + `ACTIVE` |
| `bootstrap_prompt` | 一行薄引导，指向「读本文件 execution_prompt」 |
| `execution_prompt` | 按形态填写（见下）；**禁止**粘贴整份 workflow 步骤表 |
| `platforms.*` | 至少写清当前选用的调度后端如何唤醒、醒来后 Read 本文件 |
| `mutex` | 写明「同一目的只开一条调度链」 |

`execution_prompt` 形态：

- **运维 pattern**：读 `LOOP.md` + `STATE.md` → 跑命名 pattern skill → 更新状态；week one 仅 L1。
- **多角色工作流**：加载 **init-roles**，按同目录 `RULES.md` + `debate-workflow.yaml` 跑一整轮；写回项目约定产出。

在 `AGENTS.md` 声明依赖：**init-loop**（调度）+ 若有多角色则 **init-roles**。

### A. loop-engineering 开源 CLI（运维 / 仓库健康类）

适用：daily-triage、PR babysitter、CI sweeper 等 pattern，**不必先写 shell**。

```bash
# 在项目 git 根目录（需网络）
npx @cobusgreyling/loop init . --pattern daily-triage --tool claude
npx @cobusgreyling/loop doctor .
npx @cobusgreyling/loop cost --pattern daily-triage --level L1 --cadence 1d
```

- **`--pattern`**：见上游 [patterns/registry.yaml](https://github.com/cobusgreyling/loop-engineering/blob/main/patterns/registry.yaml) 或 `npx @cobusgreyling/loop init --help`
- **`--tool claude` / `grok` / `codex` / `opencode`**：脚手架 skills + `STATE.md` + 首条调度提示
- **Cursor**：上游 **尚无** `--tool cursor` → 同一 `init` 生成 `STATE.md` / skills 后，按 [examples/cursor](https://github.com/cobusgreyling/loop-engineering/tree/main/examples/cursor) 手抄 skill；**再生成本 skill 的 `automations.yaml`**，`execution_prompt` 指向 `LOOP.md` tick
- **Week one**：仅 **L1 报告**，不自动改代码、不 auto-merge
- 初始化后：`AGENTS.md` 声明 **init-loop** + 对应 pattern skill（如 `loop-triage`）

审计：

```bash
npx @cobusgreyling/loop audit . --suggest
# 或
npx @cobusgreyling/loop doctor .
```

### B. 多角色工作流（本仓库 pattern）

适用：多角色 YAML 工作流（范例 `案例/roles/`）。多 Agent 脚手架见 **init-multi-agents** / **init-dev-multi-agents**（`AGENTS.md` + roles + workflows，无 harness.yaml）。本路径是 **Loop 调度 + init-roles 执行**。

**不强制**跑 `loop init`，可与 A 共存文件结构，但 **调度链互斥**。

1. 以 `案例/roles/` 为模板，落到项目 `agents/` 或 `.agents/`（`debate-workflow.yaml`、`RULES.md`、`roles/`）
2. **生成同目录（或默认 `.agents/`）下的 `automations.yaml`**（见上表）；`execution_prompt` 指向 init-roles + 该 workflow
3. 可选根目录 `LOOP.md` / `STATE.md`（跨轮断点）；有 `automations.yaml` 时 tick **优先**读其 `execution_prompt`，`LOOP.md` 作补充编排
4. `AGENTS.md` 声明：**init-loop** + **init-roles**
5. 调度：**优先**平台 Automation 或 Cursor Automations；全链路通常 **无需 shell**

可选 `LOOP.md` 薄编排示例：

```markdown
# Loop — Multi-role workflow
pattern: multi-role-workflow
level: L1
cadence: 见 automations.yaml schedule
tick_prompt: |
  Prefer automations.yaml execution_prompt.
  Else: Read RULES.md; load init-roles; run debate-workflow.yaml.
state: STATE.md
```

### C. 已部分初始化

- 有 workflow / `LOOP.md` 但 **缺 `automations.yaml`**：按模板补生成，`execution_prompt` 对齐现有正文
- 有 `LOOP.md` 缺 `STATE.md`：按上游模板补 `STATE.md`，`doctor` 一次
- 有 `automations.yaml` 缺 `platforms` / `mutex`：diff 补缺，不改已有 `execution_prompt`

---

## 调度后端（多能力，默认不用 shell）

**同一项目同一目的只启用一条主调度链**（多 loop 用不同 `id` / `name`）。

按环境 **从上到下** 选第一个可用项；**除非用户明确要求或必须监听本地事件**，不要用 shell。

| ID | 场景 | 做法 | Shell |
|----|------|------|-------|
| **B — cursor-automation** | Cursor IDE / Cloud，**默认** | Cursor → Automations：cron + 薄引导 = `bootstrap_prompt`；醒来 Read `automations.yaml` → `execution_prompt`。参考 [daily-triage Cursor 示例](https://github.com/cobusgreyling/loop-engineering/blob/main/examples/cursor/daily-triage.md) | 否 |
| **A — cursor-subscription** | Cloud Agent 且存在 `cursor-subscriptions-subscribe_timer` | 遵循 `~/.cursor/skills-cursor/loop/SKILL.md` **Subscription timer**；`prompt` = `bootstrap_prompt` 或等价「读 automations.yaml」 | 否 |
| **C — cursor-chat-loop** | 本地 Cursor 且用户用 `/loop 5m …` | 遵循 loop skill **Monitored shell (local)**；每 tick prompt 指向读 `automations.yaml`；或改用 **B** | 仅当用户坚持 `/loop` |
| **D — github-actions** | 团队无人值守、无 IDE | 上游 `examples/github-actions/` 或 [thin-loop](https://github.com/cobusgreyling/loop-engineering/tree/main/starters/thin-loop)；job 内同样 Read `automations.yaml` | 否 |
| **E — platform-native** | Claude Code `/loop`、Codex Automations、Grok TUI 等 | `loop init` 首条命令或平台 cron；tick 正文仍来自本仓库 `automations.yaml` | 否 |
| **F — shell-monitored** | 用户明确要求，或需 git/日志行级事件且 Automations 做不到 | 读 loop skill **Monitored shell**；哨兵 payload 含读 `automations.yaml` | **是** |
| **G — manual** | 单次或人工点跑 | 直接执行 § Tick，不挂调度 | 否 |

**Cursor 默认路径**：**生成 `automations.yaml` + 后端 B**；**不要**默认创建 `while true; sleep` 除非用户选定 F。

---

## 每次 Tick（唤醒后必做）

与调度机制无关，每轮顺序固定：

1. **读调度真相源**：定位 `automations.yaml` → 取当前条目的 `execution_prompt`（及 `schedule.status`；非 ACTIVE 则停止并说明）
2. **读编排 / 状态**（若 `execution_prompt` 或项目需要）：`LOOP.md`、`STATE.md`、或产出目录最近 `metadata.json` / `summary.md`
3. **预算与级别**（运维型）：若存在 `loop-budget`，先检查；L1 禁止自动修复
4. **执行正文**：严格按 `execution_prompt`  
   - 指向运维 pattern → 跑命名 skill，更新 `STATE.md`  
   - 指向多角色 workflow → **加载 init-roles**，执行 yaml + `RULES.md`
5. **写回**：时间戳、本轮结论、run log
6. **简短确认**：本轮级别、下一唤起来源

**禁止**：在 tick 内嵌整份 YAML 步骤表；**禁止**在本 skill 内替代 init-roles 逐步化身。

### Tick / bootstrap 最小文案（写入平台或 `/loop` 时用）

```text
Read automations.yaml → execution_prompt, then follow it (init-loop).
```

---

## 停止与变更调度

| 后端 | 停止方式 |
|------|----------|
| B Automations | 禁用/删除对应 Automation；或 `schedule.status: INACTIVE` |
| A subscription | `cursor-subscriptions-unsubscribe`（改配置须先 unsubscribe 再 subscribe） |
| F shell | 结束 tracked PID，勿再 arm |
| D Actions | 禁用 workflow |

变更 cadence 或 tick 正文：改 `automations.yaml` 后 **先停再启** 调度机制；subscription 同名重复 subscribe 为静默 no-op。

---

## 本 skill 不做什么

- 不解析 `debate-workflow.yaml` 拓扑、不逐步 `roles/*.md`（**init-roles**）
- 不把上游 **pattern 内 implementer/verifier** 细节抄在本文件
- 不默认创建 shell 循环
- **不绑定任何下游业务仓库**；只生成通用调度文件与转交约定

---

## 与上游 / 范例对照

| 来源 | 角色 |
|------|------|
| [loop-engineering](https://github.com/cobusgreyling/loop-engineering) | 运维 Loop 模式库、CLI、`STATE.md`、L1→L3 |
| `案例/roles/` | Roles 案例（debate-workflow + 五角色） |
| `案例/loop/` | Loop 自动化案例（`automations.yaml`） |
| `templates/automations.yaml` | 本 skill 生成用的调度模板（与案例同构） |
| `~/.cursor/skills-cursor/loop/SKILL.md` | Cursor `/loop` 与 subscription/shell 实现细节 |
| **init-roles** | 多角色执行引擎 |

## 落地摘要

- **运维 Loop**：`npx @cobusgreyling/loop init` → **生成 `automations.yaml`**（execution → LOOP.md）→ 选调度后端 → tick 走 § Tick  
- **多角色 + 定时**：手抄 `案例/roles/` → 对照或生成 `案例/loop/` 式 `automations.yaml`（execution → init-roles）→ 选调度后端
