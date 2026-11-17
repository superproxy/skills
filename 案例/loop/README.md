# 案例 · Loop（自动化）

给 **init-loop** 用的调度实例：平台 / `/loop` 共用同一 `automations.yaml`。

```
案例/loop/
└── automations.yaml   # schedule + bootstrap_prompt + execution_prompt
```

## 用法

```bash
mkdir -p /path/to/project/.agents
cp 案例/loop/automations.yaml /path/to/project/.agents/automations.yaml
# 按项目改 id/name/rrule/execution_prompt
```

或在项目里触发 **init-loop**：按 `init-loop/templates/automations.yaml` 生成；本目录是可对照的落地样例。

- 改间隔 / 启停 → `schedule`
- 改每 tick 做什么 → `execution_prompt`
- 改多角色步骤 → 改 workflow（见 `案例/roles/`），不要贴进本文件
