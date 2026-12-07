# 注入内容模板（阶段 7 专用）

> 本文件是 `docs-layout-quadrant` 阶段 7 的注入内容模板，**仅在执行阶段 7 注入时读取**，平时无需加载。注入时将模板原样写入目标规则文件，仅将 `start` 标记行中的版本号刷新为当前技能 version 的主.次版本号（如 `3.9.0` → `v3.9`）。

````markdown
<!-- docs-layout-quadrant:start (v3.9) -->
## 📁 aidocs/ 目录结构

本项目采用五维文档布局，由 `docs-layout-quadrant` 技能维护。AI 过程文档统一存放在 `aidocs/` 专属目录，与 `docs/`（文档站/产品文档等其他用途）隔离。AI 助手在读取/创建/修改文档时请遵循此结构。

| 目录 | 用途 | 存放规则 |
| :--- | :--- | :--- |
| `aidocs/reqs/` | 产品需求描述（PRD），记录 What——页面功能、交互流程、业务规则 [按需-决策树] | 中长周期，验收后冻结保留；废弃需求归档至 `aidocs/.archive/reqs/` |
| `aidocs/specs/` | 功能设计、架构约束、数据模型及契约 [核心资产] | 现行规范持续更新，原子接口契约和逐次决策分别维护 |
| `aidocs/plan/` | 实施计划与任务拆解 [L2 全量档落盘] | 短周期，交付后归档至 `aidocs/.archive/plan/` |
| `aidocs/tracking/` | 任务进度追踪清单 [L2 必须独立落盘] | 超短周期，验收后归档或删除 |
| `aidocs/guide/` | 面向开发者的 How-to 操作手册 [核心资产/按需] | 长周期，随功能迭代更新 |
| `aidocs/.archive/` | 统一归档目录 | 历史版本、已完成计划、废弃文档 |
| `aidocs/INDEX.md` | 知识导航入口 | 新增/删除/重命名文档后必须同步更新 |

### 文档产出分级（Doc-Tier Gate）
- 初次判档和执行中复核均使用 `docs-layout-quadrant` 的 Doc-Tier Gate。
- **L0 轻量**：零文档，关键决策可内联至 commit 或注释。
- **L1 精简**：`specs/` 必产，`guide/` 按需，计划和进度对话内维护。
- **L2 全量**：`specs/`、`plan/`、`tracking/`、`guide/` 独立落盘，追踪粒度见技能阶段 2。
- `reqs/` 为按需维度：纯技术重构可跳过（需求背景内联至 specs/）；任何档位禁止产出空壳文档

### 命名规范
- **禁止日期前缀**：文件名使用领域主体命名（如 `网关代理转发.md`），不使用 `2026-07-15-xxx.md`
- **优先中文命名**：优先使用简明中文命名文件，便于人类快速识别；英文 kebab-case 作为备选
- 文档间引用使用相对路径（如 `../specs/xxx.md`），禁止绝对路径
- 归档文件统一追加 `-archived` 后缀，移入 `aidocs/.archive/{象限}/`

### Agent-Friendly 文档头
- 新建功能文档必须在 H1 前携带最小 YAML frontmatter：`status`、`tier`、`domain`、`updated_at`；有来源时加 `source_workflow`
- `status` **全仓只用三值**：`草稿` / `生效` / `归档`（禁止 `draft`/`approved`/`delivered`/`稳定`）；`归档` 的文档必须移入 `aidocs/.archive/{象限}/`（决策 ADR 原地保留）
- 存量文档不再惰性补齐：新文档缺失即判失败，存量按技能 `references/migration-status.md` 一次性补齐
- `INDEX.md` 必须校验相对链接有效，且覆盖五个象限的全部非归档功能文档

### 接口文档子体系（可选）
- `aidocs/specs/接口文档/{domain}/` 存放原子接口契约与模块子索引，由 `doc-craftsman` 维护三级索引；全局 `INDEX.md` 只列「接口文档」域入口一行，原子文件允许元信息表头（以项目接口文档规范为准）

### 决策记录子体系（规格：specs/决策记录/）
- 目录：`README.md`（写入判据与结构）、`INDEX.md`（编号/主题/日期/状态/一句话结论）、原子文件 `ADR-####-中文主题.md`
- **何时写**：存在被否掉的替代方案、或引入了新约束、或半年后可能被重提（命中任一即写）；纯机械改动不写
- **写入方式**：一条决策一个文件，新建后在 `决策记录/INDEX.md` 顶部登记一行；全局 `INDEX.md` 只列域级入口一行
- **append-only**：不删除、不改写已生效结论；结论被推翻时新增 ADR，旧条目标 `status: 归档`（原地保留）并互链
- **边界**：`specs/` 其他文档写"系统现在是什么"，ADR 写"某次为什么选 A 不选 B"；跨项目通用结论归 `knowledge-curator`，不写在这里

### 与 docs/ 的边界
- `docs/` 若存在，归项目自由使用（文档站、产品文档等），本布局不管理、不移动其中内容
- 旧版五维 `docs/` 由 `docs-layout-quadrant` 技能的自动迁移规则（阶段 0）一次性迁移至 `aidocs/`

### 与个人知识库的边界
- 跨会话、跨项目可复用的结论/决策/踩坑/术语归 `knowledge-curator` 管理的独立知识库（`kb_root`），不写入 `aidocs/`；只对当前项目成立的事实留在 `aidocs/`
<!-- docs-layout-quadrant:end -->
````
