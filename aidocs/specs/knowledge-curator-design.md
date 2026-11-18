---
status: delivered
tier: L1
domain: 知识库策展
updated_at: 2026-11-18
source_workflow: xy-feat
---

# knowledge-curator 设计

> 一句话：新增一个可移植 Markdown 知识库策展技能，从对话中提炼可复用结论，写入独立知识库，供任意 AI 与人类读取。
> 使用说明见 [`知识库策展使用指南`](../guide/知识库策展使用指南.md)；状态说明：设计已随 v1.1.0 交付（`delivered`），真实知识库首次试跑仍未执行，见 §12。

## 1. 背景与目标

现状问题：

- 对话中产生的可复用结论（踩坑根因、选型决策、命令配方、术语）散落在会话历史，换项目后无法复用；
- 现有 `docs-layout-quadrant` / `doc-craftsman` / `lean-docs` 只管理项目交付文档（`aidocs/`），不承担跨会话、跨项目的个人知识沉淀；
- 直接复用现成 Obsidian 知识库技能会引入 Obsidian 目录约定、脚本、日志流水账，与当前约束冲突。

目标：

1. 从任意对话（不要求发生在 `aidocs/` 项目中）提炼可复用知识；
2. 写入独立知识库根目录 `kb_root`，与任何项目仓库解耦；
3. AI 有固定读取入口与限定的候选读取范围，人类可用任意 Markdown 工具查看；
4. 不依赖 Obsidian、git、Python 或插件；不新增独立脚本，校验使用类 Unix 系统命令。

非目标：

- 不归档对话原文、不生成会话纪要或时间线日志；
- 不做向量检索、MCP 服务或全文搜索引擎；
- 不替代 `aidocs/` 五维项目文档；
- 不自动提交、推送或跨设备同步。

## 2. 已确认约束

| # | 约束 | 决策 |
| :--- | :--- | :--- |
| 1 | 存储格式 | 纯 Markdown + 标准相对链接，任意编辑器可读 |
| 2 | 库位置 | 本次用户指定路径 → `KB_ROOT` → 配置文件的 `kb_root`；均未提供才询问，不强制持久化配置 |
| 3 | 无流水账 | 不建会话/日志目录；归档目录 `.archive/`（点开头、英文、隐藏） |
| 4 | 项目专属知识 | 不做硬规则；技能询问「进库还是留项目文档」，由用户决定 |
| 5 | 校验 | 不写独立校验脚本；执行变更级系统命令，具体命令以技能 `references/checks.md` 为唯一来源 |
| 6 | 查看软件 | Obsidian 只是可选视图，不作为依赖；不使用 Dataview/Templater/wikilink |
| 7 | 版本化 | 不依赖 git；用笔记内 `## History` + `.archive/` 承载演化 |

## 3. 方案选择

| 方案 | 做法 | 结论 |
| :--- | :--- | :--- |
| A 直接安装成品 | 安装 `obsidian-second-brain` / `claude-obsidian` 等 | 否：目录约定、logbook、脚本与约束冲突，改造成本高于自建 |
| **B 借鉴自建** | 读参考技能源码，提炼机制，按本仓库规范重写 | **选定** |
| C 只写协议 | 只在全局规则写读取协议 + 模板 | 过渡方案，缺少路由与护栏，不作为最终形态 |

### 3.1 借鉴清单

| 来源 | 借鉴机制 | 落点 | 明确不借 |
| :--- | :--- | :--- | :--- |
| autograph | LOOKUP 四态（ADD/NOOP/UPDATE/SUPERSEDE）、Compiled Truth + History、Related 链接协议、description 作搜索片段、归档只读 | 阶段 2 查重、笔记模板、链接规范、`.archive/` 规则 | Python 脚本、schema.json、Ebbinghaus 衰减、touch/access_count |
| karpathy-wiki | purpose 锚定、结构化 diff 更新、先分类再提取、实体类型裁剪 | 读取协议、`AGENTS.md`、更新确认、type 枚举 | `raw/` 不可变源、`log.md`、Obsidian CLI、OCR |
| llm-wiki-kit | 按类型只加载一个模板、页面规则、lint 检查项 | `references/templates.md` 组织方式、阶段 5 校验清单 | 脚本、`log.md`、wikilink、kebab-case 强制 |
| obsidian-second-brain | `/save` 的抽取维度（人物/项目/决策/任务→裁剪为结论/决策/踩坑/术语）、更新优先于新建 | 阶段 1 抽取信号、阶段 2 合并 | logbook、48 命令体系、Obsidian 绑定、定时 agent |

参考快照（仅供本次借鉴，不持续同步）：

| 仓库 | commit | 许可 |
| :--- | :--- | :--- |
| `SherwinQ/karpathy-wiki` | `1443d530918f` | 仓库未声明（仅借鉴思路，不复制文本） |
| `smixs/autograph` | `4549de36fe6e` | MIT |
| `AnisurRahmann/llm-wiki-kit` | `565ca104c8de` | MIT |
| `eugeniughelbur/obsidian-second-brain` | 仅读 README，未取源码 | MIT |

模板全部按本仓库风格重写，不整段复制上游文本。

## 4. 知识库结构

```text
{ kb_root }/
├── README.md                  # 人读入口：域导航（无时间线）
├── AGENTS.md                  # 库内 AI 协议：目的、读取顺序、写入规则
├── AI-INDEX.md                # AI 检索入口：域表 + 读取协议（≤40 行）
├── 知识/
│   └── {域}/
│       ├── INDEX.md           # 域索引：主题表（≤80 行）
│       └── {主题}.md          # 原子笔记（≤150 行）
├── 模板/                       # 人类用模板（AI 读技能 references）
│   ├── note.md
│   ├── decision.md
│   └── glossary.md
├── 附件/                       # 图片与超过 30 行的代码/日志
└── .archive/                   # 按原域保存完整历史副本；旧路径另留 stub
```

规则：

- **不建** `会话/`、`日志/`、`daily/`、`raw/`、`outputs/`；
- 域数量从 3 个起步，最多 8 个；初始建议 `前端工程` / `AI协作` / `工具链`，由 `taxonomy.md` 维护并可被 `kb_root` 现有目录覆盖；
- 普通检索显式跳过 `.archive/`，不依赖各编辑器的隐藏目录行为；
- 归档保存至 `.archive/{原域}/<原文件名>-archived.md`，冲突追加 `-2`、`-3` 等未占用后缀；保留原正文与全部 History，仅更新状态、日期并添加替代说明。旧路径单独保留重定向 stub，不覆盖已有归档。

三个入口文件职责：

| 文件 | 读者 | 内容 | 规模 |
| :--- | :--- | :--- | :--- |
| `README.md` | 人 | 域导航、使用说明 | ≤60 行 |
| `AGENTS.md` | 任意 AI | 库目的、读取顺序、写入规则、禁止事项 | ≤30 行 |
| `AI-INDEX.md` | 任意 AI | 域表、读取协议 | ≤40 行 |

## 5. 文件契约

### 5.1 frontmatter

```yaml
---
type: note                 # note | decision | glossary
domain: 前端工程
description: "用 --mode + .env.[mode] 区分构建环境，变量需 VITE_ 前缀"
tags: [vite, 构建]
status: stable             # draft | stable | archived
updated_at: 2026-11-18
source: "对话 2026-11-17 · 项目 skills"
project: ""                # 可选；仅项目专属知识填写
---
```

**必填仅 4 项**（`type` / `description` / `status` / `updated_at`）。其余字段按需填写，缺失不视为违规——必填项越多，无校验兜底时实际恪守率越低。

| 字段 | 必填 | 规则 | 缺失后果 |
| :--- | :--- | :--- | :--- |
| `type` | **是** | `note` / `decision` / `glossary`，决定章节骨架 | 无法确定模板，阻塞落盘 |
| `description` | **是** | 一句话搜索片段，禁止重复标题；≤60 字；查重关键词来源 | 阻塞落盘；检查值非空且格式合法 |
| `status` | **是** | `draft`（待验证）/ `stable`（已验证）/ `archived`（被替代） | 阻塞落盘；核实后填写 |
| `updated_at` | **是** | 内容变更（UPDATE / SUPERSEDE / 归档）时更新为当日；**纯读取、NOOP、仅改索引时不得更新** | 阻塞落盘；填写合法日期 |
| `domain` | 否 | 与所在目录名一致；从路径推导，冗余字段 | 以所在目录为准 |
| `tags` | 否 | 2–5 个，小写，中英文均可；仅用于人工检索 | 查重退回标题 + `description` |
| `source` | 否 | 对话日期 + 项目名；项目专属时附文件路径文本 | 溯源缺失，不阻塞 |
| `project` | 否 | 项目专属知识才填 | 视为跨项目知识 |

### 5.2 类型与章节骨架

| type | 章节骨架 | 适用 |
| :--- | :--- | :--- |
| `note` | 结论 → 适用场景 → 核心内容 → 原理与取舍 → 操作步骤 → 坑与边界 → 相关 | 知识、方案、配方、排错 |
| `decision` | 结论 → 背景 → 选项对比 → 决定与理由 → 后果与复盘点 → 相关 | 选型、架构、取舍 |
| `glossary` | 定义 → 说明 → 相关 | 术语、缩写、易混概念 |

约束：

- 没有内容的章节**不写标题**，禁止空壳章节；
- 单篇 ≤150 行，不设凑行数下限；超出先拆分或把细节放 `附件/`；
- 代码片段 ≤30 行，超出放 `附件/`，笔记内只留链接与结论。

### 5.3 链接与命名

```markdown
同目录：  [Vite 多环境构建](Vite多环境构建.md)
跨目录：  [域索引](../前端工程/INDEX.md)
禁止：    绝对路径、file://、新写 [[wikilink]]
```

- 正文必须链接本域索引；有真实相关笔记时再互链，空域首篇只链接索引，禁止虚构链接；
- 链接修复范围分两级，禁止无差别全库扫描：
  - **单篇移动/重命名**：只修复指向该文件的入链。若库内无反向索引，用 `rg -l '<旧文件名>' "$kb_root/知识" -g '*.md'` 定位候选，逐条核对后修改；
  - **合并 / 归档 / 结构性变更**：允许对 `"$kb_root/知识"` 做一次全库链接扫描，`-g '*.md'` 限定，自动跳过 `.archive/`；
- 主题文件名用简明中文（备选英文 kebab-case），禁日期前缀；同域内唯一。

### 5.4 更新与替代（四态）

| 判定 | 条件 | 动作 |
| :--- | :--- | :--- |
| **ADD** | 无同主题既有笔记 | 新建笔记 + 索引 |
| **NOOP** | 已记录且无变化 | 停止，不改 `updated_at` |
| **UPDATE** | 同主题新增信息，结论未变 | 重写对应章节，更新 `updated_at` |
| **SUPERSEDE** | 新结论与现值矛盾 | 有依据时重写当前结论；旧值移入 append-only `## History`（日期 · 旧值 · 新值 · 依据）；整篇废弃转经确认的阶段 6 完整归档 |

禁止行为：同一主题并存两条互相矛盾的当前结论；把「补充：……」不断追加到正文末尾。

## 6. 索引与读取协议

### 6.1 `AI-INDEX.md`

```markdown
# AI 知识索引

> 读取协议：本文件 → 相关域 INDEX → 命中的原子笔记；普通读取不扫全库，治理例外见 AGENTS.md；跳过 .archive/ 与 archived stub。

| 域 | 域索引 |
| :--- | :--- |
| 前端工程 | [INDEX](知识/前端工程/INDEX.md) |
| AI协作 | [INDEX](知识/AI协作/INDEX.md) |
```

- 只做空间导航，**不维护「最近新增」「更新时间线」，也不维护笔记数**：计数是第二份真相，每次增删都要复核，收益几近于零（域内笔记数由域 `INDEX.md` 的行数天然表达）；
- 新增域时只追加一行；删除域前必须先确认该域已清空。

### 6.2 域 `INDEX.md`

```markdown
# 前端工程 · 知识索引

| 主题 | 类型 | 状态 | 一句话 | 文件 |
| :--- | :--- | :--- | :--- | :--- |
| Vite 多环境构建 | note | stable | --mode 区分环境 | [Vite多环境构建.md](Vite多环境构建.md) |
```

### 6.3 `AGENTS.md`（库内协议，≤30 行）

```markdown
# 知识库 AI 协议

- 目的：沉淀跨项目可复用的结论，不存对话原文与过程记录。
- 读取：AI-INDEX.md → 相关域 INDEX → 命中笔记；跳过 .archive/ 与 archived stub。
- 写入：必须走 knowledge-curator 技能；禁止直接散写笔记。
- 格式：frontmatter 必填 type/description/status/updated_at；标准 Markdown 相对链接；单篇 ≤150 行；至少 1 条出链。
- 冲突：结论被推翻时旧值移入 History；完整归档到 .archive/<原域>/，旧路径留 stub，不覆盖历史。
- 扫描：普通读取不扫全库；经确认的合并/归档可对知识目录做一次限定 Markdown 的入链定位。
- 禁止：密钥、token、客户真名、内部 IP/域名；抽取前过滤，校验不回显敏感正文。
```

### 6.4 读取开销（按当前规模，不做多级预算）

本库是单用户、单篇 ≤150 行的原子笔记库，无「先读索引再读全文」的取舍必要性。**初版不引入 L0–L3 分级预算**，只在库规模超过以下阈值时再启用分层（届时由用户决定）：

| 当前规模 | 读取方式 | 单次开销参考 |
| :--- | :--- | :--- |
| ≤50 篇 | 直接读 `AI-INDEX` + 目标域 `INDEX` + 命中笔记 | 索引 ≤1k tokens，笔记 1–2k tokens/篇 |
| 50–200 篇 | 同上，查重时追加域内 `rg` 限定 | 增加一次窄查询 |
| >200 篇 | 才考虑分级预算、反向索引或向量检索 | 需用户决策后引入 |

普通整理先读 AI-INDEX、目标域与相关域索引，再读少量候选笔记；跨域归属不明时可读取所有域索引，不扫全库正文。用户指定的合并清单按实际范围读取，不受三篇候选预算限制。

## 7. 技能工作流

阶段、授权闸门、出入口与具体命令以 [`SKILL.md`](../../skills/knowledge-curator/SKILL.md) 和按需 references 为唯一执行来源，本节只记录设计契约：

1. 先判断 SKIP，再解析本次指定路径、环境或配置；仅访问本次获准的库，不强制修改全局配置。
2. 确定材料范围，抽取前过滤敏感信息；价值闸门按每个问题的实际分支处理，省时间且可复用不是降档条件。
3. 读取目标域和相关域索引，再按核心名词、同义表述读候选；AI-INDEX 仅导航，不承担跨域主题查重。命中字符串不等于语义重复。
4. 判定 ADD / NOOP / UPDATE / SUPERSEDE；按类型模板精确落盘，首篇只链接域索引，有真实相关笔记时再互链。更新与替代维护 History，不改动无关内容。
5. 同步域索引；新建域时同步 AI-INDEX。校验命令统一维护在 [`checks.md`](../../skills/knowledge-curator/references/checks.md)，不在设计文档复制第二份。
6. 用户明确要求合并/归档时进入 S3，两篇也可；仅发现五篇以上重叠时只建议治理。具体清单获授权后，先验证合并目标，再保存完整归档、旧路径 stub 并修复入链。

归档副本按原域隔离，冲突使用未占用后缀，不覆盖已有归档；原正文与全部 History 必须保留。旧版平铺归档不自动迁移。复制后先比对原文一致，更新状态、日期和新增导航后再改旧路径。归档历史链接按原位置解释，不批量改写历史正文。

校验先静默检查敏感模式，再查 frontmatter 实际值与枚举/日期、文件链接（包括带锚点路径）、域索引链接和恰好一次的索引登记；命令错误不能解释为无命中。敏感模式只提供有限覆盖，客户真名与内部地址仍需上下文判断。锚点自身须另核实，不冒充文件存在性校验结果。

## 8. 与现有技能边界

| 场景 | 归属 |
| :--- | :--- |
| 项目内五维目录、档位判定、生命周期归档、`aidocs/INDEX.md` | `docs-layout-quadrant` |
| 单篇结构化文档、接口契约、巨石拆解 | `doc-craftsman` |
| `aidocs/` 瘦身、SSOT 聚合、检索阻断 | `lean-docs` |
| 端到端功能开发 | `xy-feat` |
| 跨会话/跨项目的经验、决策、踩坑、术语 → 知识库 | **`knowledge-curator`** |

与 `aidocs/` 的关系：

- 对话发生在采用五维规范的项目时，项目专属事实优先写 `aidocs/`，知识库只收跨项目结论；
- 对话发生在无 `aidocs/` 的项目或非项目场景时，技能不假设任何目录结构，按 KB-Tier Gate 独立判断；
- 引用项目文件只写文本（`source: 项目 X · src/xxx.ts`），不写跨目录链接。

## 9. 技能文件结构

```text
skills/knowledge-curator/
├── SKILL.md                 # ≤500 行，五章节（触发/依赖/工作流/护栏/模板）
└── references/
    ├── templates.md         # note / decision / glossary + 索引 + AGENTS 模板
    ├── taxonomy.md          # 域清单、type 判定、抽取信号、反例
    ├── evals.md             # ≥3 应触发 + ≥2 不应触发及修复回归
    └── checks.md            # 变更级校验命令唯一来源
```

`SKILL.md` 要求：

- frontmatter `name: knowledge-curator` + 中文 `description`（WHAT + TRIGGER + SKIP）；
- 触发：`/knowledge-curator`、「整理这次对话」「沉淀到知识库」「记到知识库」；会话收尾时只提示不自动写；
- SKIP：项目文档结构、单篇文档编写、`aidocs/` 瘦身、正在进行的代码开发；
- 护栏 ≤8 条：不猜路径、不写流水账、不静默覆盖、不写敏感信息、不越界相邻技能、不建空壳、不自动提交、归档不删除。

## 10. 验证方式

| 项 | 方式 | 可执行命令 |
| :--- | :--- | :--- |
| 静态规范 | 五章节齐全、护栏 ≤8、正文 ≤500 行、frontmatter 有 `name`/`description` | 按仓库编写规范解析 frontmatter、核对章节与护栏数量 |
| 触发评测 | `references/evals.md` ≥3 应触发 + ≥2 不应触发，逐条核对 | 见 `references/evals.md` |
| 链接与索引 | 本次新建文档的相对链接与 `INDEX.md` 登记 | 技能 `references/checks.md` 的敏感模式、frontmatter、链接与索引命令 |
| 首次试跑 | 在隔离临时库验证首篇、同名归档冲突、历史保留及索引；真实库需单独获得路径与访问授权 | 技能工作流演练 + 变更校验命令回归 |
| lint/typecheck/test | 类型检查不适用；Markdown 规范静态检查和内嵌 shell/awk 命令回归适用，不能以纯文档跳过命令验证 | — |

## 11. 风险与取舍

| 风险 | 对策 |
| :--- | :--- |
| 知识库变垃圾场 | KB-Tier Gate + 三问 + 默认跳过 |
| 查重成本随库增长 | 两级索引 + 相关域索引复核 + 域内限定查询，普通读取不扫全库正文 |
| 无 git 导致演化丢失 | `## History` + 按域完整归档 + 防重名覆盖 + 旧路径 stub；不物理删除 |
| Obsidian 用户失去 wikilink 图谱 | 标准 Markdown 链接在 Obsidian 中同样支持反链与图谱 |
| 无脚本导致全库校验缺失 | 只做变更级校验；库 >200 篇后由用户决定是否引入脚本 |
| 必填字段越多越难恪守 | 必填压到 4 项（`type`/`description`/`status`/`updated_at`），其余按需 |
| 索引维护成本 | 不维护笔记数、最近更新等第二份真相；域索引行数即事实 |
| 项目知识与知识库双源 | 用「跨项目可复用」判定，项目细节留 `aidocs/` |

## 12. 验证状态

- 本次修复对应技能版本 `1.1.0`；以临时库和内嵌命令回归验证，不读写真实知识库，不持久化库路径。
- 修改前已复现空字段、正文伪装 frontmatter、带锚点断链漏报，以及文件名与正文不同导致的误报；行为演练确认首篇链接和归档保留规则冲突。
- 修改后 19 项临时样本回归分别在 Bash 与 zsh 下通过，覆盖合法首篇、空值、非法枚举/日期、字段重复、断链、敏感输出约束、索引登记和模板围栏；另修复 zsh 特殊变量 `path` 导致命令搜索路径损坏的问题。
- `skill-creator` 自带 `quick_validate.py` 因当前 Python 缺少 PyYAML 未能执行；未安装依赖，使用可用工具按本仓库规范验证。
- 真实知识库首次试跑未执行，需用户另行指定库路径和访问范围；不将临时库验证描述为真实库验收。

## 参考来源

- `SherwinQ/karpathy-wiki` @ `1443d530918f`：https://github.com/SherwinQ/karpathy-wiki
- `smixs/autograph` @ `4549de36fe6e`：https://github.com/smixs/autograph
- `AnisurRahmann/llm-wiki-kit` @ `565ca104c8de`：https://github.com/AnisurRahmann/llm-wiki-kit
- `eugeniughelbur/obsidian-second-brain`：https://github.com/eugeniughelbur/obsidian-second-brain
- Obsidian AI 技能清单（实测结论）：https://github.com/zhuyansen/awesome-obsidian-ai-skills
