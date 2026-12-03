# Agent-Friendly 文档头规范

> 执行 docs-layout-quadrant 阶段 3、新建或修改 aidocs 功能文档、或做存量文档补头时读取本文件。

## 最小模板

```markdown
---
status: 草稿        # 草稿 | 生效 | 归档（全仓唯一枚举，定义见编写规范 §2.3.1）
tier: L1            # L0 不落盘；L1 | L2 必填
domain: 网关代理转发  # 与文件名所属领域保持一致
updated_at: 2026-08-25
source_workflow: xy-feat  # xy-feat 或独立调用来源；无来源时可省略
---
```

## 三值语义（全仓统一，禁止第四种值）

| 值 | 定义 | 位置约束 |
| :--- | :--- | :--- |
| `草稿` | 未定稿：待验证、待确认、WIP。可被引用，但不作依据 | 原位 |
| `生效` | **当前唯一有效结论**；被引用时默认取它 | 原位 |
| `归档` | 不再现行，保留可查 | 五维文档必须移入 `aidocs/.archive/{象限}/`；`specs/决策记录/` 的 ADR 原地保留 |

- `废弃`、`被替代`、`已完成`、`delivered`、`稳定` 都**不是状态值**——原因写进 `aidocs/INDEX.md` 的「归档原因」列，状态只三选一。
- 同一主题不得并存两份 `生效` 的相反结论；冲突必须显式收敛。
- **状态与位置必须一致**：`归档` 不得出现在 `aidocs/{reqs,specs,plan,tracking,guide}/`（ADR 目录除外）；`.archive/` 内必须是 `归档`。校验命令见 [migration-status.md](migration-status.md)。
- **存量补头**：按正文判断是否待验证、已经生效或已被替代。已有状态按编写规范 §2.3.1 转换。盘点与操作步骤见 [migration-status.md](migration-status.md)。
- 无保留价值的文档列入待删除清单，说明恢复条件并取得确认后删除。确认前保留原文件。
