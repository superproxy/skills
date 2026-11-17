# 案例 · Roles（多角色辩论）

给 **init-roles** 用的完整实例：求真辨伪五角色 + `debate-workflow.yaml`。

```
案例/roles/
├── debate-workflow.yaml
├── RULES.md
└── roles/
    ├── collector.md
    ├── challenger.md
    ├── reasoner.md
    ├── judge.md
    └── optimizer.md
```

## 用法

```bash
# 落到项目 agents/ 或 .agents/
cp -R 案例/roles/* /path/to/project/agents/
```

定时跑：用 **init-loop** 生成 `automations.yaml`，`execution_prompt` 指向 init-roles + 本 workflow。自动化文件范例见 `案例/loop/`。
