# 版本变更历史

> 本文件是 `xy-feat` 的历史变更记录（xy-feat）。正文只保留指针。
> 升级兼容排查、回归定位或追溯规则来源时读取；变更日志以 Git 历史为准，本文件保留版本级摘要。

> 以下为历史记录；现行顺序与授权规则以 v6 正文为准。

- **v6.3.0** (2026-12-07)：行为保持型重构走独立模式（既有测试全绿为基线，不伪造 RED）；补 L2 恢复入口、plan/tracking 最小头、Execution State 标题约束与复用旧节规则；INDEX 更新收口到阶段 6；brainstorming 受用户全局规则约束时改走降级流程；版本历史外置到本文件。
- **v6.2.1** (2026-12-07)：引用统一的替代验证出口，同步独立技能、内联流程和阶段 4 评测。
- **v6.2.0** (2026-12-07)：接入渐进式 Spec 验收、执行中档位复核和契约核对，对齐 L2 追踪及两条执行路径的证据要求。
- **v6.1.1** (2026-12-03):
  - **状态三值枚举硬切**：同步全仓 `status` 唯一三值（`草稿` / `生效` / `归档`），清理阶段 4/6 正文及降级参考文档中残留的 `draft` / `approved` / `delivered` / `archived`。
  - 阶段 6 接口契约拆分复用 `doc-craftsman` 的独立接口判据。
- **v6.1.0** (2026-11-18):
  - **知识沉淀接驳（可选增强）**：阶段 6 新增步骤 3.5——向用户一句话提示「是否有换个项目仍成立的结论需要沉淀」，由用户决定是否调用 `knowledge-curator` 写入独立个人知识库；本工作流不自动写入，也不把项目专属事实写进知识库。本地技能依赖表同步登记该可选接驳与不可用跳过策略。
  - **护栏收敛为 7 条**：`L1 状态必须可恢复` 并入「档位判定先行」，同一约束不在两处重复维护。
- **v5.7.0** (2026-09-01):
  - **接口契约原子化拆分（可选增强）**：阶段 6 新增可选接驳 `doc-craftsman`——design/guide 中接口契约部分 >300 行且含 ≥2 个独立接口时，拆分为 `aidocs/specs/接口文档/{domain}/` 原子文件并维护三级索引，design/guide 保留架构决策与接口总览链接；`doc-craftsman` 不可用时跳过不视为违规（对齐 docs-layout-quadrant v3.3 的 specs 子结构放行）。
- **v5.6.0** (2026-08-30):
  - **ponytail 可选增强整合**：新增独立增强技能族 ponytail——阶段 1 借 `ponytail lite` 做 Draft YAGNI 快查、阶段 3 引入实现风格阶梯与 `ponytail:` 简化标记、阶段 5 追加 `ponytail-review` 过度工程专项审查与 `ponytail-debt` 债务收割。全部为可选增强，未安装时静默跳过，不新增护栏与降级文件。
  - **优先级宪法**：工作流纪律（TDD Iron Law、阶段出口、档位、Git 授权闸）优先于 ponytail；阶段 1 借档即还（送审后 `stop ponytail`），持久模式不跨阶段边界。
- **v5.5.0** (2026-08-25):
  - **跨会话可恢复**：L1 档新增 `Execution State` 快照出口，设计批准、任务完成、验证通过均同步写入 specs。
  - **机器可读文档头**：所有新建功能文档统一携带 `status / tier / domain / updated_at`，必要时记录 `source_workflow`。
  - **阶段映射显式化**：新增 xy-feat 阶段 6 与 docs-layout-quadrant 阶段 3-7 的映射表，消除调用歧义。
  - 降级流程与触发评测集同步补强恢复、frontmatter 和 INDEX 校验用例。
- **v5.4.0** (2026-08-21):
  - **文档产出分级接入（Doc-Tier Gate）**：与 docs-layout-quadrant v3.1.0 对齐，阶段 0 新增**档位判定**步骤（L0 轻量零文档 / L1 精简核心资产 / L2 全量五维），判定结果决定各阶段文档产出量：
    - **L0**：不建任何 `aidocs/` 文件，方案内联确认，plan/tracking 不落盘
    - **L1**：`specs/` 必产 + `guide/` 按需；`plan/`、`tracking/` **对话内维护不落盘**（废除 "/xy-feat 上下文 tracking 强制创建"）
    - **L2**：五维全出，tracking/ 在多 Agent 并行时强制创建保并发安全
  - **护栏新增**："档位判定先行"与"禁止空壳文档"（L1 档禁止生成空白 plan/tracking 占位）。
  - **文档命名表更新**：specs/guide 标注核心资产，plan/tracking 标注仅 L2 落盘。
  - **阶段 6 对齐**：guide 产出按档位（L1 有团队使用价值才写）；生命周期归档仅在 L2 有落盘文件时执行。

- **v5.3.0** (2026-07-31):
  - **五维文档根目录迁移**：与 docs-layout-quadrant v3.0.0 对齐。五维文档根目录从 `docs/` 迁移至专属目录 `aidocs/`（reqs/specs/plan/tracking/guide/.archive/INDEX.md 全部位于 `aidocs/` 下），`docs/` 留给项目其他用途；SKILL.md 及 references/ 全部降级文件中的路径引用同步更新。

- **v5.2.0** (2026-07-24):
  - **弹性降级对齐**：与 docs-layout-quadrant v2.5.1 对齐。阶段 0 目录准备改为"核心三支撑（specs/ + plan/ + guide/）+ tracking 强约束 + reqs 按决策树"；阶段 1 增加 reqs/ 内联降级说明；阶段 2 明确 tracking/ 在 `/xy-feat` 下强制创建；阶段 6 增加内联 Checklist 整体归档处理。
  - 文档命名表标注 `tracking/` 为 `[xy-feat强制必选]`。
- **v5.1.0** (2026-07-23):
  - **归档方案统一**：specs/plan/tracking 旧版统一追加 `-archived` 后缀并移入 `aidocs/.archive/{象限}/`，废弃 `[DONE]` 标记与象限内 `.archive/` 子目录方案，与 docs-layout-quadrant v2.3.0 对齐。
  - **规则文件注入并入阶段 6**：docs-layout-quadrant 的规则文件注入（向 AGENTS.md/CLAUDE.md 注入 docs 结构说明标记块）明确为阶段 6 职责，xy-feat 不新增独立阶段。
- **v5.0.0** (2026-07-23):
  - **打破逻辑死锁**：交换阶段 5 与阶段 6 顺序，调整为`验证 → 审查收尾(阶段 5) → 指南产出与归档(阶段 6)`，彻底解决 CR 子代理找不到已归档文件的死锁问题。
  - **TDD 逃生通道**：增加 VDD (Validation-Driven Development) 模式判定，解决纯 UI/CSS、配置文件和无单测场景下的流程死锁。
  - **测试去重**：阶段 5 收尾增加 Git Diff 检测，自阶段 4 后源码无变更时跳过重复全量测试。
  - **并发写安全**：约束并行子代理禁止写全局 tracking.md，统一由主编排代理集中更新。
  - **交互体验升级**：阶段 1 引入一站式 Draft 呈现，阶段 2 引入 Git 原子提交批量预授权。
  - **护栏精简**：从 8 条精简为 5 条硬边界约束。
- **v4.3.0** (2026-07-22): 规范 YAML Frontmatter 与 superpowers 依赖模式，抽取 references 降级流程。
