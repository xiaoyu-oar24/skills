# AI Skills 集合库

自定义 AI 代理技能（Skills）的集合仓库，专为现代 AI 辅助编程工具设计。每个技能聚焦一个具体的工程场景，通过标准化的 `SKILL.md` 文件指导 AI 完成任务。

## 技能列表

当前共 **13 个技能**：

| 技能 | 当前版本 | 描述 |
|------|:---:|------|
| `xy-feat` | v6.5.0 | 端到端功能开发工作流（档位判定 → 需求澄清 → 方案设计 → 规划分解 → TDD/VDD 执行 → 验证 → 审查 → 指南与合规整理 → 交付集成；L1/L2 设计与计划须在阶段 3 前一次人工批准，或按闸门记录明确豁免），优先调用 superpowers，未安装时降级为内联流程；另整合 ponytail 可选增强（不可用时跳过） |
| `docs-layout-quadrant` | v3.9.0 | 文档五维布局（reqs / specs / plan / tracking / guide）与产出分级（L0/L1/L2 Doc-Tier Gate），以 aidocs/ 专属目录规整 AI 过程文档，支持旧版 docs/ 自动迁移、`specs/接口文档/` 与 `specs/决策记录/` 子体系放行、全仓中文三值状态（草稿/生效/归档）与规则文件注入 |
| `doc-craftsman` | v1.3.0 | 结构化文档内容契约与接口文档原子化：One API One File 原子文件 + Hub-and-Spoke 三级索引（域总索引、模块子索引、原子文件）与共享约定下沉，支持编写接口契约、架构规范、业务需求、操作指南与 `specs/决策记录/` 原子 ADR（两级导航），目录级扫描诊断并批量拆解混杂多主题的巨石文档（单主题长文按结构放行不拆）、自愈相对路径链接 |
| `lean-docs` | v1.6.0 | 文档瘦身与检索治理：归档过期 plan/tracking、特性群 SSOT 聚合、精简活文档流水账（豁免 append-only 的 `specs/决策记录/`）、单主题长文结构校验不转拆、紧凑 INDEX 索引、多 AI 工具检索阻断，降低 Token 消耗 |
| `knowledge-curator` | v1.3.0 | 知识库策展：从对话中提炼**跨项目可复用**的结论、决策、踩坑与术语，写入独立于任何仓库的纯 Markdown 知识库（两级索引 + 任务类型与新增/更新/不动两层判定 + 长文结构放行 + `## History` 演化），不绑定 Obsidian、不依赖 git、不产生对话流水账 |
| `self-check-trinity` | v1.2.0 | 依次评估并执行适用的 lint、typecheck、test，按四态出证，三项均不适用时记录替代验证结果 |
| `uniapp-wechat-scaffold` | v1.0.3 | 基于 UniApp + Vue 3 + TypeScript + Pinia + uv-ui 的微信小程序脚手架生成器 |
| `audit-vue-biz-component` | v1.2.1 | 审计基于 Element Plus 二次封装的 Vue3 B端业务组件（四维评分报告，只读不改码） |
| `unified-api-response` | v1.1.5 | 强制所有 JSON API 返回统一的 `{ code, message, data }` 响应结构 |
| `api-name-drift-defense` | v1.1.4 | 防御第三方库版本升级导致的 API 重命名/移除/签名变更问题 |
| `health-probe-discipline` | v1.1.4 | 服务探针端点（health/readiness/liveness）规范约束，覆盖 Node / Java / Python 多技术栈 |
| `z-paging-best-practices` | v1.0.4 | z-paging 分页组件的最佳实践指南（fixed 模式 + slot 插槽布局、下拉刷新、上滑加载及布局防踩坑） |
| `code-search-discipline` | v1.2.1 | 代码搜索纪律：codegraph 可用时优先语义探索，否则降级受限搜索；grep 必须限定目录级 path 或 include 文件类型过滤器（禁止裸搜 `src/` 根）、绕开 node_modules/uni_modules/static 等风险目录 |

> 版本号以各技能 `SKILL.md` 的 frontmatter `version` 为唯一来源；升级技能时同步更新本表。

## 文档技能组（四技能协同）

`xy-feat`、`docs-layout-quadrant`、`doc-craftsman`、`lean-docs` 构成一个互补技能组，围绕 AI 过程文档全生命周期分工协作，任一技能不重复实现其余技能的职责：

| 技能 | 分工 | 职责 |
|------|------|------|
| `xy-feat` | 工作流入口 | 端到端功能开发全流程；阶段 6 指南产出与文档合规整理时调用 `docs-layout-quadrant`，并按需调用 `doc-craftsman` 拆分接口契约 |
| `docs-layout-quadrant` | 五维骨架 | 目录结构、档位判定（Doc-Tier Gate L0/L1/L2）、生命周期归档、`aidocs/INDEX.md` 全局索引、规则文件标记块注入；放行 `specs/接口文档/` 与 `specs/决策记录/`（append-only）子体系 |
| `doc-craftsman` | 内容契约 | 单篇结构化文档编写（接口契约七节结构、原子 ADR 六节结构）、巨石文档原子化拆解（含目录级扫描诊断，单主题长文按结构放行不拆）、接口文档三级索引与决策记录两级导航；遵循五维骨架不重复实现 |
| `lean-docs` | 治理收敛 | 冗余流水账精炼（豁免 append-only 的 `specs/决策记录/`）、特性群 SSOT 聚合、INDEX 紧凑化、检索噪音阻断；结构混杂拆解让位 `doc-craftsman`（单主题长文不转拆） |

**路由速查**：端到端开发功能 → `xy-feat`；文档放哪 / 要不要写文档 / 生命周期归档 → `docs-layout-quadrant`；文档内容怎么写 / 拆巨石 / 接口文档索引 → `doc-craftsman`；文档太啰嗦 / 堆积 / 降 Token → `lean-docs`。

### 与 knowledge-curator 的边界

`knowledge-curator` 与上述四技能**不是替代关系**，而是管理不同作用域的文档：

| 维度 | 文档技能组（四个） | `knowledge-curator` |
|------|------|------|
| 作用范围 | 当前项目仓库内的 `aidocs/` | 独立于任何仓库的个人知识库（`kb_root`） |
| 内容性质 | 项目交付物：需求、设计、计划、追踪、指南 | 跨会话、跨项目复用的结论 / 决策 / 踩坑 / 术语 |
| 写入时机 | 开发过程中由 `xy-feat` 调度 | 用户主动要求沉淀，或会话收尾时询问 |

**分流规则**：只对当前项目成立的事实留在 `aidocs/`；换个项目、换个人仍然成立的结论才进知识库。对话发生在采用五维规范的项目里时，项目专属事实优先写 `aidocs/`。

## 目录结构

```
/
├── aidocs/                        # 项目知识与执行文档（五维，按 Doc-Tier Gate 产出）
│   ├── INDEX.md                   # 知识索引导航
│   ├── reqs/                      # 产品需求与验收口径，含独立索引
│   ├── specs/                     # 现行系统约定与功能 Spec 草稿，含独立索引
│   │   ├── 项目规范/               # 可反复适用的项目开发和审查规则
│   │   ├── 决策记录/               # 原子 ADR 与索引（append-only，不参与瘦身归档）
│   │   ├── 任务边界自律守则.md
│   │   ├── 文档产出分级判定.md
│   │   ├── knowledge-curator-design.md
│   │   ├── 技能审计报告-深度综合版.md
│   │   └── ...
│   ├── plan/                      # 执行计划 [L2 全量档落盘]（短周期，脚手架）
│   ├── tracking/                  # 进度跟踪 [L2 全量档落盘/多Agent强制]（超短周期，脚手架）
│   ├── guide/                     # 按项目角色和操作任务维护，含独立索引
│   │   ├── 术语与值集表.md
│   │   ├── 知识库策展使用指南.md
│   │   ├── superpowers.md
│   │   └── ...
│   └── .archive/                  # 统一归档目录（历史版本、已完成计划、废弃文档）
├── skills/                        # 技能容器目录（每个技能一个子目录，核心为 SKILL.md）
│   ├── xy-feat/
│   ├── docs-layout-quadrant/
│   ├── doc-craftsman/
│   ├── lean-docs/
│   ├── knowledge-curator/
│   ├── self-check-trinity/
│   ├── uniapp-wechat-scaffold/
│   ├── audit-vue-biz-component/
│   ├── unified-api-response/
│   ├── api-name-drift-defense/
│   ├── health-probe-discipline/
│   ├── z-paging-best-practices/
│   └── code-search-discipline/
├── superpowers-main/              # superpowers 技能集源码副本（xy-feat 优先调用链来源，不纳入版本控制）
├── README.md
├── CLAUDE.md
└── AGENTS.md
```

## 安装与使用

技能目录自带 `SKILL.md`，不需要构建产物。按所用工具把**技能子目录**挂到对应位置：

| AI 工具 | 挂载位置 | 说明 |
|------|------|------|
| opencode | `~/.config/opencode/skills/skills/` | 克隆本仓库后，将 `skills/<name>/` 整个目录复制或软链到 `~/.config/opencode/skills/skills/<name>/`；内置技能系统自动加载 |
| Claude Code | 项目 `CLAUDE.md` | 在 `CLAUDE.md` 中写引导语：*"若用户指令匹配 `/<skill-name>`，通过 Read 工具读取 `skills/<name>/SKILL.md` 并遵循其工作流。"* |
| Codex / 其他 | 项目 `AGENTS.md` | 同上，写引导语指向 `skills/<name>/SKILL.md` |
| Cursor / Windsurf | `.cursorrules` / `.windsurfrules` | 将技能的核心规则部分复制并追加到规则文件 |

> **生效机制**：修改或新增技能后，正在运行的会话不会自动感知变更——opencode 需重启编辑器或新建会话，Claude Code 需重启会话，Cursor 需 `Reload Window`。
>
> `CLAUDE.md`、`AGENTS.md`、`superpowers-main/` 在当前 `.gitignore` 中，不会随仓库分发；跨机器使用时需自行保留或重新生成。

## 开发

所有技能严格遵循 `aidocs/specs/项目规范/AI规则与技能统一编写规范.md`，每个 `SKILL.md` 必须包含：

- **🎯 触发条件** — 何时激活
- **⚙️ 依赖与先决条件** — 所需工具、版本依赖与降级路径
- **📖 标准工作流** — 分阶段执行步骤与阶段出口
- **⛔ 行为护栏** — 安全约束（≤ 8 条）
- **📝 模板与范例** — `<Bad>` / `<Good>` 代码参考

同时应满足：正文 ≤ 500 行、`description` 同时回答 WHAT + TRIGGER + SKIP、`references/evals.md` 维护触发评测集（≥3 应触发 + ≥2 不应触发）。

编写细节、渐进式披露拆分模式、技能组合纪律与发布前检查清单见 [AI 规则与技能统一编写规范](aidocs/specs/项目规范/AI规则与技能统一编写规范.md)；仓库内有哪些文档、各自处于哪个象限，见 [aidocs/INDEX.md](aidocs/INDEX.md)。

## 许可与来源

`skills/` 下的技能为本仓库自维护技能；`superpowers-main/` 是第三方 superpowers 技能集（Jesse Vincent，MIT License）的源码副本，其许可以该目录下的 `LICENSE` 为准。
