# 📚 项目知识索引

> 本文件是 aidocs/ 目录的导航入口，按业务领域组织。新增文档时必须同步更新此索引。

## 审计报告
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| 技能体系深度综合审计报告（第3版·现役） | specs | [技能审计报告-深度综合版.md](specs/技能审计报告-深度综合版.md) |
| 技能审计历史记录汇总（第2版 + 通用标准版 + 修复 + 快照合并） | specs | [技能审计历史记录汇总.md](specs/技能审计历史记录汇总.md) |

## 架构设计
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| 项目结构重构设计 | specs | [project-refactor-design.md](specs/project-refactor-design.md) |
| 文档产出分级判定（历史背景与现行判据入口） | specs | [文档产出分级判定.md](specs/文档产出分级判定.md) |
| 渐进式 Spec 优化建议（已采纳） | specs | [渐进式Spec优化建议.md](specs/渐进式Spec优化建议.md) |
| 渐进式 Spec 修复建议（已采纳的取舍与回归用例） | specs | [渐进式Spec修复建议.md](specs/渐进式Spec修复建议.md) |

## 决策记录
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| 决策记录索引（原子 ADR 的域级入口，规则与条目见其目录） | specs | [决策记录/INDEX.md](specs/决策记录/INDEX.md) |

## 知识库策展
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| knowledge-curator 设计 | specs | [knowledge-curator-design.md](specs/knowledge-curator-design.md) |
| knowledge-curator 使用指南 | guide | [知识库策展使用指南.md](guide/知识库策展使用指南.md) |

## 需求文档
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| 暂无文档 | reqs | 暂无 |

## Agent 行为规范
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| 任务边界自律守则 | specs | [任务边界自律守则.md](specs/任务边界自律守则.md) |

## 技能开发与编写指南
| 文档 | 象限 | 文件 |
| :--- | :--- | :--- |
| AI 规则与技能统一编写规范 | guide | [AI规则与技能统一编写规范.md](guide/AI规则与技能统一编写规范.md) |
| 术语与值集表（全仓命名与取值入口） | guide | [术语与值集表.md](guide/术语与值集表.md) |
| Superpowers 技能速查 | guide | [superpowers.md](guide/superpowers.md) |
| 四象限协作协议 | guide | [四象限协作协议.md](guide/四象限协作协议.md) |
| lean-docs 特性群治理标准 | guide | [lean-docs特性群治理标准.md](guide/lean-docs特性群治理标准.md) |

## 📦 归档文档
> 历史文档统一存放于 `aidocs/.archive/`，此处仅作分类概括（总行数 ≤ 5，不展开长列表）：
- specs ×7：审计报告（v2/通用版/修复）、诊断与重构建议、布局设计、修改检查、xy-feat 工作流优化方案 —— 均已闭环或被新版合并替代
- plan ×1：项目结构重构执行计划 —— 已交付
- tracking ×4：追踪与审查报告 —— 均已验收闭环

> 活跃文档现状：`plan/` 与 `tracking/` 当前无活跃文档（均已交付归档）；`reqs/` 暂无文档。

---

## 象限说明

| 象限 | 路径 | 定位 | 生命周期 |
| :--- | :--- | :--- | :--- |
| 需求文档 | `reqs/` | 产品需求描述（PRD），记录 What——页面功能、交互流程、业务规则 [按需-决策树] | 中长周期 — 验收后冻结保留 |
| 设计规范 | `specs/` | 功能设计、架构约束、数据模型及契约 [核心资产] | 长周期 |
| 执行计划 | `plan/` | 实施计划与任务拆解 [L2 全量档落盘] | 短周期 — 交付后追加 `-archived` 归档至 `.archive/plan/` |
| 进度跟踪 | `tracking/` | 任务 Checklist [L2 必须独立落盘] | 超短周期 — 验收后归档至 `.archive/tracking/` 或删除 |
| 使用指南 | `guide/` | 面向开发者的 How-to 操作手册 [核心资产/按需] | 长周期 |
| 归档 | `.archive/{象限}/` | 统一归档目录 | 历史版本、已完成计划、废弃文档 |

> **specs 子体系**：`specs/接口文档/`（接口契约，`doc-craftsman` 维护三级索引）与 `specs/决策记录/`（原子 ADR，只追加不改写）各自维护域内索引；全局索引只列域级入口一行，不逐条展开。
>
> **文档产出分级（Doc-Tier Gate）**。首次判档与执行中复核使用同一闸门。文档随档位产出，L1 快照记录在 specs 的 `Execution State`。 [现行判据](../skills/docs-layout-quadrant/SKILL.md) · [分级决策背景](specs/文档产出分级判定.md)
>
> **状态枚举迁移完成 · 2026-12-03**：全仓状态统一为 `草稿 / 生效 / 归档`，此后新文档缺失 frontmatter 一律判失败。
