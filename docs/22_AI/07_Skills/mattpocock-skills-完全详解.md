---
order: 1
title: mattpocock/skills 技能集完全详解
date: 2026-12-19 19:24:40
index_img: https://janycode.github.io/img/posts/mattpocock-skills-完全详解/20261220105627.png
tags:
  - ai
  - 大模型
  - Skills
categories:
  - 22_AI
  - 07_Skills
---

> 来源：AI Hero 官方文档站 <https://www.aihero.dev/skills>（数据截至 2026 年 10 月，对应 Skills v1.3）
> 仓库：<https://github.com/mattpocock/skills> · 许可证 MIT · 共 27 个 skill
> 支持平台：Claude Code、Cursor、Codex、Copilot 等任何支持 skill 文件的 Agent

## 一、项目概览

**mattpocock/skills** 是 Matt Pocock（TypeScript 教育者、Total TypeScript 作者）出品的一套面向"真正工程师"的 AI 编程技能集。它的核心理念是：

1. **Agent 的质量取决于你给它的流程**：放任 AI 自由发挥，它会写出"看起来合理但悄悄腐蚀代码库"的代码。
2. **一个 skill 封装一个好习惯**（拷问计划、写规格、审查 diff），让 Agent 每次都以同样可信的方式执行。
3. **技能形成链路**：每个 skill 的输出是下一个 skill 的输入，单步调优即可让整个工作流持续改进。

### 1.1 安装方式

| 方式 | 命令 | 特点 |
| --- | --- | --- |
| npx 安装（通用，可挑选 skill，写入可编辑文件） | `npx skills@latest add mattpocock/skills` | 适合 Claude Code / Cursor / Codex / Copilot；用 `npx skills update` 更新 |
| Claude Code 插件市场（全量只读托管） | `claude plugins install mattpocock-skills` | 自动更新，skill 带前缀 `mattpocock-skills:` |

挑选安装示例（会自动带上依赖 skill）：

```
npx skills@latest add mattpocock/skills --skill=grill-with-docs --skill=grilling --skill=domain-modeling
npx skills@latest add mattpocock/skills --skill=implement --skill=tdd --skill=code-review
```

### 1.2 六大分类总览（27 个 skill）

| 分类 | 定位 | 包含的 skill |
| --- | --- | --- |
| Getting Started（入门设置） | 配置一次，全局生效 | setup-matt-pocock-skills、ask-matt |
| The Main Flow（主流程） | 从想法到上线的骨架链路 | grill-with-docs、to-spec、to-tickets、implement、code-review、retro |
| Shaping（塑形） | 探索开放问题，产出决策 | wayfinder、prototype、research |
| Engineering（工程维护） | 维护代码库与 issue 健康度 | improve-codebase-architecture、diagnosing-bugs、triage、wizard、implement-spec |
| Productivity Skills（生产力） | 面向人的工作流，与代码无直接关系 | grill-me、handoff、to-questionnaire、teach、wait-what、writing-for-agents |
| Reference Skills（参考层） | 可复用的词汇/规则层，供其他 skill 调用 | pr、codebase-design、domain-modeling、grilling、tdd |

### 1.3 主链路全景图

```
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
                 （implement-spec 是 implement 的并行替代：一次跑完整张任务图）
```

两条入口车道汇合于 `ready-for-agent`：

- **自己发起的工作**：grill → spec → tickets → implement
- **外部涌入的工作**（bug 报告、外部 PR）：triage → implement

### 1.4 版本演进

| 版本 | 日期 | 关键变化 |
| --- | --- | --- |
| 早期 | 2026-04/05 | /handoff、/prototype、Ubiquitous Language → /grill-with-docs、ADR 机制 |
| v1.0 | 2026-06-18 | 63% token 削减、/ask-matt、/writing-great-skills（现 writing-for-agents） |
| v1.1 | 2026-07-08 | /wayfinder（原 decision-mapping/pathfinder）、/to-spec（原 to-prd）、/to-tickets、grilling 改进 |
| v1.2 | 2026-08-05 | /wait-what、/writing-for-agents（原 writing-great-skills）、Claude Code 插件、/wizard 毕业 |
| v1.3 | 2026-10-05 | /implement-spec、/pr、/retro、CONTEXT.md 更名 GLOSSARY.md |

已退役/合并的 skill：ubiquitous-language（并入 domain-modeling）、design-an-interface（并入 codebase-design）、qa、request-refactor-plan、batch-grill-me（并入 grilling）、diagnose（更名 diagnosing-bugs）。

---

## 二、Getting Started（入门设置）

### 2.1 /setup-matt-pocock-skills —— 一次性仓库配置

**一句话**：回答关于一个仓库的三个问题（issue 放哪、triage 标签叫什么、领域文档放哪），把答案写成 `docs/agents/` 下的 markdown 文件。每仓库只需跑一次，是所有工程类 skill 的前置。

**产出文件**：

| 文件 | 落位 | 说明 |
| --- | --- | --- |
| issue-tracker.md | docs/agents/ | issue 跟踪器配置（GitHub / GitLab / 本地 markdown / 其他） |
| domain.md | docs/agents/ | 领域文档布局（GLOSSARY.md + docs/adr/） |
| triage-labels.md | docs/agents/ | triage 标签映射（仅当安装了 triage skill） |
| Agent skills 块 | CLAUDE.md 或 AGENTS.md | 指向上述文件的导航指针 |

**三个决策**：

1. **Issue 跟踪器**：GitHub（需 gh CLI）/ GitLab（需 glab CLI）/ 本地 markdown（`.scratch/<feature>/`，无需远程）/ Other（Jira、Linear、Azure DevOps 等，用一段描述你的工作流，skill 记录原文，下游 skill 照着执行）。
2. **Triage 标签**：默认沿用五个规范名（needs-triage、needs-info、ready-for-agent、ready-for-human、wontfix）。
3. **领域文档**：默认单上下文（根 GLOSSARY.md + docs/adr/）；识别到 monorepo 信号时提供多上下文 GLOSSARY-MAP.md。

**注意**：它是提示驱动的 skill，会先读你的 git remote、CLAUDE.md、GLOSSARY.md，给出提议并等你确认才写入；不会执行 `gh label create`（标签映射只是映射表，需自己建标签）；没有用户级全局模式，配置必须随仓库提交。

### 2.2 /ask-matt —— 技能路由器

**一句话**：描述你所处的情境（不知道从哪开始的想法、涌入的 bug 报告、跑得太长的会话），它告诉你该用哪个 skill 或哪条 skill 序列，以及人工决策点在哪，然后停下——只推荐，不执行。

**五种路由**：

1. **主流程**：想法到上线（grill → spec → tickets → implement 或 implement-spec → review → retro），含原型支线和"spec+tickets 拆分"支线（仅多会话构建值得）。
2. **入口匝道（on-ramps)**：外部涌入的工作（triage）或过于庞大模糊的努力（wayfinder）汇入主流程。
3. **代码库健康**：improve-codebase-architecture 巡检，产出想法再进主流程。
4. **独立技能（standalones）**：prototype、research、to-questionnaire 等。
5. **词汇层**：codebase-design 与 domain-modeling 两个参考层。

**关键概念——阶段边界（phase boundary）**：一个会话内的工作分阶段（拷问、实现、QA），只有阶段交界处才需要问"上下文怎么办"。决策树顺序：Continue（继续，唯一保持一手上下文的方式，优先排除）→ /clear（身后全部可弃）→ /handoff（工作需要移动：换 harness/目录/同事/分叉）→ Subagent（任务足够独立可挂机）→ /compact（兜底默认）。

**已知问题**：它是手工维护的地图而非扫描已安装 skill，可能报"未安装"（因多数 skill 设了 disable-model-invocation，实际已装，直接敲斜杠命令即可）；对其他 skill 行为的描述基于自己的一行摘要，未必准确，重要决策前可要求它先读目标 SKILL.md。

---

## 三、The Main Flow（主流程六大步）

### 3.1 /grill-with-docs —— 拷问计划并落盘文档

**一句话**：在代码库里就一个计划/设计采访你，直到双方对它达成同一理解，过程中把敲定的词汇和硬决策写进仓库（有状态）。它是主流程的头。

**核心机制**：

- 本体只有一行：委托 grilling（采访）+ domain-modeling（落盘），两者必须同时安装。
- 术语敲定的瞬间就写入 GLOSSARY.md（逐条实时，不是最后一次性写入）。
- 决策需同时满足三道门槛才写成 ADR（docs/adr/）：难以逆转 + 缺上下文会令人惊讶 + 真实权衡的结果。多数会话产 0 个 ADR 属于正常。
- 其余所有讨论结果只留在对话里，会话结束应直接喂给 to-spec 而不是 /clear。

**选用判断**：不在工作目录 → grill-me；单会话能搞定 → grill-with-docs；太大需多会话 → wayfinder；决策卡在别人脑子里 → to-questionnaire。也可对无任何文档的老仓库使用（说"帮我给仓库建文档"）。

### 3.2 /to-spec —— 把对话凝成规格说明书

**一句话**：把刚谈完的对话转写成一份 spec（规格说明），作为单个 issue 发布到跟踪器。不再采访你——决策已经做完，它只负责记录。

**触发条件**：构建大到单个会话装不下、必须跨多个会话拆分时才值得走这一步；单会话能装下的直接 implement。

**核心概念——接缝先行（seams before prose）**：写任何文字之前，先勾画特性将被测试的接缝（seam）并与你确认。优先用已有接缝、选最高层的接缝、理想数量是 1 个。tdd 只在预先约定的接缝上工作，code-review 会对照 spec 检查，未经约定的接缝会成为审查发现。

**要点**：

- spec 是决策记录，不是决策场所；写了你没说过的东西就是缺陷。
- spec 打 ready-for-agent 标签含义是"无需再 triage"，注意 AFK agent 可能误吞整份 spec（可在提示里显式排除或事后摘标签）。
- wayfinder 地图清空后喂主地图 issue：`/to-spec #<map_issue>`。
- 从 /to-spec 到 /to-tickets 之间不要 clear/compact（大 spec 从跟踪器取回可能被截断）。
- 重构/模块边界类工作与用户故事模板契合度差，改用其"实现决策/测试决策"小节。

### 3.3 /to-tickets —— 把 spec 切成示踪弹工单

**一句话**：把 spec（或对话、计划）拆成一组建带阻塞关系的工单（ticket）发布到跟踪器，每张都是"示踪弹"：窄但完整纵穿所有层（schema、API、UI、测试），落地即可单独演示；体量按一个全新上下文窗口设计。

**核心规则——垂直切片，反对水平分层**：水平切片（一层一张票）导致每张票的验收标准要伸进别的票的地盘，集成前没有任何东西可验证。有团队按层切 26 张票，每关一张票平均要跑约 20 次 agent，四分之三是返工。

**流程**：先找预重构（prefactoring，"先让变更变容易，再做容易的变更"）并排最前 → 呈编号清单并向你确认（粒度、阻塞边、合并/拆分）→ 你批准后才发布。

**阻塞边（blocking edges）**：本地 markdown 模式写在 `.scratch/<feature>/issues/<NN>-<slug>.md` 每票一文件、按依赖排序；真实跟踪器用原生阻塞链接/子 issue（GitHub 用 `gh issue create --parent`、`gh issue create --blocked-by 12,15`）。无阻塞的票构成"前沿（frontier）"即可领取。

**宽面重构例外（expand-contract）**：单一机械变更波及全库时（改列名、改共享符号类型），按"扩展（新旧并存）→ 分批迁移（按包/目录一张票一批，都被扩展票阻塞）→ 收缩（删旧形式，被所有迁移票阻塞）"排序。

**注意**：过度拆分是最常见问题（三行改动拆 12 张票），在确认环节要求合并即可；dispatch 是手动的——看板数前沿票、开对应数量新会话；implement 不会自动关票，需自己更新状态。

### 3.4 /implement —— 把工单建成代码

**一句话**：对着一张工单/spec/刚谈好的计划写代码：驱动 tdd 在接缝处测试先行、边写边 typecheck、最后跑 code-review 并提交到当前分支。绝不重开计划——没有采访、没有澄清、不提替代方案。

**单次运行五步**：

1. 读工单/spec，推导接缝。
2. 在预先约定的接缝处驱动 tdd，一次一个红绿切片。
3. 频繁 typecheck，随写随跑单测文件。
4. 结束前跑一次全量测试。
5. 跑 code-review，提交到当前分支。

**节奏**：一次运行只做一张票；票间 clear 上下文（clear → implement → commit → clear）。一张非平凡工单烧 100k+ token 属正常，超了说明票太大，回 to-tickets 拆。

**注意**：

- 提交前跑的 code-review 看 `<fixed-point>...HEAD`，不含未提交改动，所以可能"看不到变更"——先提交再 review 是有效替代。
- 不建分支、不开 PR（可在调用语里覆盖："提交到分支并开 PR"）。
- 不关票、不勾验收框、不处理 review 发现——自己做。
- 并行多张 /implement 共用一个 checkout 会互相污染（共享工作目录/index/HEAD，出现过 amend 落到别人提交、stash 消失），并行用 implement-spec。
- `/implement #2` 会先从跟踪器取票并复述标题确认。

### 3.5 /code-review —— 双轴代码审查

**一句话**：审查 HEAD 与你指定的固定点（commit/分支/tag/main/HEAD~5）之间的 diff，沿两条独立轴各跑一个子代理：**Standards**（代码是否遵循本仓库写法）与 **Spec**（代码是否做了来源 issue/spec 要求的事）。两轴永不合并排名，报告各给一个最严重问题，拒绝评出单一赢家。

**Standards 轴**：读本仓库的规范文档（CODING_STANDARDS.md、CONTRIBUTING.md 等），文档缺失时回退内置基线；基线含 Fowler《重构》第 3 章的 12 种代码坏味（神秘命名、重复代码、依恋情结、数据泥团、基本类型偏执、重复 switch、霰弹式修改、发散式变化、夸夸其谈通用性、消息链、中间人、被拒绝的遗赠），每条都是"可能的"启发式判断且必须附修复建议；仓库文档永远覆盖基线；两轴都跳过 linter 已强制的内容。

**Spec 轴查找 spec 顺序**：commit 信息里的 issue 引用 → 你传入的路径 → docs/specs/.scratch 下按分支/特性名匹配 → 问你。找不到 spec 就跳过该轴并声明，不臆造需求。

**注意**：

- 与 Claude Code 内置 /code-review 重名冲突：插件市场安装带前缀可区分；裸安装会遮蔽内置。可在 harness 层改名或 fork。
- 已知 bug：子代理可能再次调用 /code-review 递归繁殖（曾达 50+ 个 agent），fork 修复是在两个子代理简报里加一句"不要调用 /code-review 或再生成 agent"。
- 审查发现是假设不是证据，动手前核对每条的引用；不要循环跑到"干净"为止——每次都会发现新问题（判断类发现不收敛），按有引用的线索行动然后停。
- 更好在新鲜会话里跑（自己审自己是确认偏误）；每票审一次 + 分支尾再总审一次的组合最稳。

### 3.6 /retro —— 会话复盘，改进 agent 环境

**一句话**：回顾一次编码会话（默认当前会话，或指向 session log 里的某次），找出 agent 挣扎的时刻，按严重度列出候选改进，改进对象是 agent 的**环境**而非代码。只提议，你选中才落地。

**改进落位分类**：

| 会话中出现的问题 | 修复方式 |
| --- | --- |
| agent 找文件/事实耗时太长 | 在它常读的文件里加导航指针 |
| 犯了工具能拦住的错 | 自动化检查（lint 规则、类型、测试、pre-commit、CI） |
| 审查者漏判误类错误 | 给审查 agent 的 CODING_STANDARDS.md 规则 |
| AGENTS.md/CLAUDE.md 过大 | 把引导内容外移到 standards 或检查 |
| 某工具调用贵而无获 | 精简或替换该工具 |
| 引导文件里全是无效行 | 删掉 no-op |
| agent 够不到所需信息 | 扩权（dev server 日志 tee 到文件、只读访问） |

**核心思想**：标准属于**审查者**而非实现者（实现会话上下文压力最大，审查会话只有一个 diff，有空间应用规则）；机械性违规（禁用 API、import 形态、文件位置）配可失败的确定性检查，只有真正的判断类内容才写成文字；新规则永不进 AGENTS.md（它无差别占用每个会话）。仓库连 pre-commit/CI 都没有时，这本身就是一条发现。

**注意**：平滑的会话没什么可学，别每次都跑；它只看一个会话，不会审计自己上月提议的规则（老规则需自己修剪：频繁对好代码报错就是该删的信号）；每个候选必须能回溯到会话记录里的具体时刻，删掉那些通用建议。

---

## 四、Shaping（塑形三件套）

### 4.1 /wayfinder —— 大型努力的决策地图

**一句话**：接手一个单会话装不下的努力（能说出终点、看不清路线），在跟踪器上画一张由**决策工单**组成的共享**地图**，逐张解决直到路线清晰。只规划不施工——每张票问一个问题，答案是决策而非构建切片；地图清空即交棒（交给 to-spec），绝不续写到代码。

**地图结构**（单一 issue，标 wayfinder:map，子 issue 为票）：

1. **Destination（终点）**：任何票存在之前先写下并确认。
2. **Decisions so far**：每张已关票一行摘要加链接（地图是索引不是存储）。
3. **Not yet specified（战争迷雾）**：能预感但还说不尖锐的决策；判据是"现在能否把问题精确陈述"。票解决后迷雾毕业成新票。
4. **Out of scope**：终点之外的工作永不毕业。

**四种决策票类型**（均带 wayfinder:<type> 标签）：

| 类型 | 模式 | 适用 | 解决方式 |
| --- | --- | --- | --- |
| grilling | HITL（人在环） | 默认，谈得拢的问题 | 新会话里 grilling + domain-modeling |
| prototype | HITL | "该长什么样/该什么行为"，谈不拢 | prototype，票链接产物 |
| research | AFK（挂机） | 工作目录之外的事实 | research 子代理，research/ 分支并行跑 |
| task | 两者皆可 | 无需决策但有手工活卡住决策（开通权限、搬数据） | agent 能做则做，否则给人精确清单 |

**前沿（frontier）**：开放、无阻塞、未被认领的票集合；会话动手前先把票 assign 给自己作为认领；引用票用名字不用裸编号。

**注意**：

- 最常见失误是 agent 在地图会话里写生产代码（Notes 可豁免"只规划"默认值，但 Notes 由 agent 写，等于被约束者自己持有豁免权——看到疑似实现票按误类型处理）。
- 地图范围要收敛到一个有界终点（一个 epic），"实现 V1"式大摊子会掉进瀑布陷阱（有用户 27 张票编到第 13 张全作废）；积极用原型暴露不确定性，wayfinder 是"原型最大化"不是"计划最大化"。
- grilling 冗长（三段式问题）是未解决的头号抱怨，缓解：降低推理档位、全局 CLAUDE.md 写"提问用平实语言"。
- 并行取票要慎重（两个 grilling 会话共享零上下文会重复问你刚答过的问题；原型票 agent 可能自己选方案关票，选择权在你）。

### 4.2 /prototype —— 用即弃代码回答设计问题

**一句话**：写一次性的、回答单一问题的代码。"即弃"是对写法的约束而非销毁承诺：不写测试、不纠错、不抽象、不持久化——这些都不助于学习你要学的那一件事。两样东西留下来：答案进真实代码，原型进 main 之外的 `prototype/<name>` 分支留作证据。

**两条分支**（问题决定走哪条）：

1. **"这个逻辑/状态模型对不对？"** → 产出单个可分享 HTML 文件：自带标注状态面板（每次点击后重渲染）、自由把玩按钮、带引导的 walkthrough 标签页（每场景一 tab 附按键顺序）；全部用领域语言标注，可发给设计师/PM/领域专家自行试用；底层逻辑是纯模块（reducer/状态机/函数组）无 DOM 代码，验证后可直接搬进真实代码。
2. **"这该长什么样？"** → 同一路由下多个**结构性迥异**的 UI 变体（浮动底栏 + `?variant=` URL 参数切换）；变体必须在结构上分歧而非配色；尽量渲染在真实页面、真实数据密度下（空页面judge出来的变体永远"看着挺好"）。

**信号**：发现自己开始"加固"原型（加测试、接真库、为未来场景泛化）就说明已停止原型；别人说出"等等这不应该可能"或"咦我一直以为 X"就是抓到了想法层面的 bug，这正是原型的目的。

**注意**：不要用原型回答谈得拢的问题（那是 grilling 的事），也不要原型整个应用（没有自然停止点，最终会把原型规范写的代码送上生产）；原型在独立会话跑（handoff 进 handoff 回），只带回答案。

### 4.3 /research —— 引用源研究，后台执行

**一句话**：通过阅读"拥有答案的源"来回答问题，产出一个带引用的 Markdown 文件放进仓库。只认一手源（官方文档、源代码、spec、一方 API），每个论断回溯到拥有它的源——博客转述 API 而官方文档可达时，它不会照搬博客。答案不落在对话里，落在文件里。

**机制**：阅读跑在**后台 agent** 里，你继续干活，它逐条论断溯源、写一个 md 文件、汇报路径。研究是"委派的跑腿"不是"外包的思考"——文件供你拷问/规划/设计，决策仍是你做。

**注意**：

- 已知头号 bug（issue #530）：后台 agent 可能再孵一个后台 agent（曾实测单任务 450k token、三个重叠运行），调用后盯任务列表，见重名任务立即停掉。
- 文件去留：社区共识是留 ADR 不留 research 文件（记录的是写当日为真的东西，过期比没有更糟），放 Obsidian/独立知识库/issue 均可。
- 无高信任源白名单，模型自己判断——唯一保护是每条论断的引用，随手点开两三个验证是否落在一手源上。
- 没有停止准则：给窄问题（一个 API、一个行为、一个版本声明），别"研究一下 X"。
- wayfinder 会为每张 research 票自动孵一个 /research 子代理并行跑（research 票是"一票一会话"规则的唯一例外）。

---

## 五、Engineering（工程维护五件套）

### 5.1 /improve-codebase-architecture —— 架构巡检报告

**一句话**：扫描代码库寻找"可深化的模块"（浅模块：接口几乎和被隐藏的实现一样复杂），写成自包含 HTML 报告，然后对你选中的候选跑 grilling。全程不改代码——产出是一场对话加临时目录里的一个 HTML 文件。

**两道过滤**：候选必须过**删除测试**（删掉该模块，复杂度是消失在更小接口后=通过，还是散落到 N 个调用方=不通过）；默认先读近期提交历史、聚焦高频变更路径（没人碰的代码里的深化是收不回成本的返工）。

**产出**：HTML 报告（`<tmpdir>/architecture-review-<timestamp>.html`），每候选一张卡（涉及文件、摩擦点、平实语言方案、以 locality/leverage 计的收益、前后图、强度徽章 Strong/Worth exploring/Speculative），报告末尾给首推候选，然后停下问你选哪个。选中后进入 grilling（约束、接缝后藏什么、哪些测试幸存、深化后接口长什么样），产出决策进 to-spec。

**四大使用场景**：日常保养（隔几天跑一次防结构腐化）/ 大构建前（指着 spec 问"怎么让这个变更变容易"，最有效的用法）/ 棕地审计（大型无结构仓库摸底）/ 遗留测试（写测试前找缺失的接缝）。

**注意**：不想被 grilling 就在调用语里说"别拷问我，只出报告"（最常见抱怨，弱模型会跳过报告直接采访）；报告依赖 CDN 的 Tailwind/Mermaid，离线或安全钩子环境会裸奔——可要求内联 CSS 和手绘 SVG；一个候选一会话，其余转成票；极端失控的老遗留库（八年陈）效果有限，先 grill-with-docs 建词汇再跑。

### 5.2 /diagnosing-bugs —— 六阶段硬核排障

**一句话**：对硬 bug/性能回归跑六阶段诊断：建复现 → 最小化 → 排序假设 → 插桩 → 带回归测试修复 → 清理。核心闸门：**紧凑反馈回路**建立之前不允许形成任何理论——一条命名命令、已跑过一次、对这个 bug 变红、修好变绿。

**阶段闸门**：

| 闸门 | 必须成立 |
| --- | --- |
| 进阶段 2 | 一条已跑过且贴出红色输出的命名命令 |
| 进阶段 3 | 复现已复现且已最小化（剩余每个要素都必需） |
| 进阶段 4 | 3-5 个排序的、可证伪的假设（各带预测），测试前先给你看 |
| 进阶段 5 | 探针一一对应预测、一次一变量、每条调试日志带 `[DEBUG-a4f2]` 式标签 |
| 完成 | 原复现不再复现、插桩清理干净、提交信息点名正确的假设 |

**回路建设手段**（按偏好排序）：接缝处失败测试 → dev server 的 curl/HTTP 脚本 → fixture 输入的 CLI 快照 diff → 无头浏览器脚本 → 重放捕获 → 一次性 harness → 属性/模糊循环 → git bisect 工具 → 差分回路（新旧对比）→ HITL bash 脚本（兜底，skill 自带 hitl-loop.template.sh 模板）。**紧凑**的定义：快（秒级）、确定、尖锐（断言你的确切症状而非"没崩"）、agent 可独立运行。偶发 bug 的目标不是干净复现而是**提高复现率**（循环触发、并行、加压、注睡眠）。

**注意**：模型自动触发阈值偏敏感（简单问题也会被拉进全套流程），说"直接回答别诊断"或在 harness 关掉模型触发；阶段 5 之前没有人工闸门（想拦就在调用语里说）；复现输出可能带密钥——脱敏是你的责任；regression test 只有在存在"正确接缝"（测试按调用现场真实发生的方式演练 bug 模式）时才写，接缝太浅就明说，缺接缝本身就是一条发现。

### 5.3 /triage —— 外来 issue 分诊

**一句话**：处理跟踪器上**别人创建**的 issue（原始 bug 报告、功能请求、外部 PR），把每个条目推过分诊状态机，最终变成 agent 就绪简报、给报告人的具体问题、或带记录理由的关闭。自己建的票（to-tickets 产物）已是 agent 就绪，不要跑 triage。

**状态机**：每条目恰好一个类别角色（bug / enhancement）+ 一个状态角色（needs-triage / needs-info / ready-for-agent / ready-for-human / wontfix）。

**先验证再简报**：bug 按报告人步骤复现；PR 检出分支跑相关测试；结果三选一（确认+代码路径 / 复现失败 / 细节不足——最强的 needs-info 信号）。同趟还跑两个检查：**冗余检查**（按领域概念搜代码库看功能是否已实现）与**先前拒绝检查**（读 `.out-of-scope/` 目录，按概念匹配而非关键词，命中就给你看旧决策问你還认不认）。

**agent 简报**：ready-for-agent 时贴的结构化评论，此后是契约、原始报告只是上下文；简报写**类型、签名、行为契约**，永不写文件路径和行号（票可能在 ready 状态躺几周，代码会变）；每条 AI 评论以"> *This was generated by AI during triage.*"开头。

**wontfix 三情形**：已实现（评论指向现功能，不写 out-of-scope）/ 拒绝 bug（礼貌解释关闭）/ 拒绝 enhancement（`.out-of-scope/` 一概念一文件的设计文档式记录，列出所有提过此请求的 issue）。

**注意**：五状态不够用是最高频诉求（blocked/deferred/implemented 均未落地，自行加仓库本地附加标签）；标签不存在是已知 bug（setup 只写映射不建标签，自己 `gh label create`）；批量跑全积压时明确要求逐条读评论（廉价列表不含评论，有用户因此给三条"已修复建议关闭"的票又写了简报）；配 Linear/glab/本地 markdown 均可。

### 5.4 /wizard —— 生成人工设置向导脚本

**一句话**：生成一个交互式 bash 脚本，带着人类一步步走完手工流程（配第三方服务、跑一次性迁移、项目状态迁移）：按序开 URL、说点什么要点的、抓回你输入的值写进 .env 和 GitHub secrets。**agent 只写不跑**，脚本在你机器上跑。

**流程**：先圈定范围——读仓库（.env*、docker-compose*、框架配置、CI 里所有 secrets.*/vars.* 引用，每个引用都是向导必须产出的值）→ 给你有序 stage 清单确认 → 才把每个 stage 映射到人类要走的精确路径（不知当前 UI 就问你或查文档，不臆造点击）。

**值去向决策**：仅本地开发要 → .env；CI 要且敏感 → GitHub secret；CI 要且公开 → GitHub variable；两边都要 → 双写；纯动作（拨开关、升级套餐）→ 无值。

**模板已解决全部 UX**：进度+剩余时间、确认门、跨平台开 URL（含 WSL）、密钥盲输、幂等 .env upsert、gh secret/variable 写入、收尾总结（写了什么、哪些没做成要手工）。STAGES 标记以上是固定库，每个向导只写 stage。

**注意**：API 密钥不进模型上下文（agent 不跑脚本，密钥盲输直落文件；但圈定范围时你贴进聊天里的键照样进上下文）；中途无后退键，Ctrl-C 重跑时已存的值会作为默认值回显（Enter 跳过、只重输错的）；一次性迁移跑完即删，团队复用的设置路径提交进 scripts/ 并链到 README。

### 5.5 /implement-spec —— 并行子代理一次建成整个 spec

**一句话**：把 spec 及其工单一趟跑完：编排 agent 把每张票交给一个在**独立 git worktree** 里干活的实现子代理，把完成的分支合入单一**集成分支**，对结果跑一次 code-review，然后关票。把工单读作**任务图**而非清单——阻塞边决定谁能开工，任何时刻"前沿"上的票全部同时跑。

**前置**：已配置的 issue 跟踪器；带阻塞边的票（to-tickets 产物）；支持后台子代理 + 独立 worktree 的 harness（否则只是更慢的 implement）。

**实现者三步**：确认 worktree 基于集成分支 → tdd 红绿建票 → 汇报完成前把集成分支尖端合回自己分支（保证落盘是 fast-forward）。子代理之间通过**上下文指针**（spec、票、共享探索笔记、早期提交）而非粘贴摘要沟通。

**注意**：

- code-review 只在所有票落地后跑一次（中途跑会把未建的票当失败去"修"）；曾出现审查-修复循环跑四小时——看到第二次广域审查开始就让它做聚焦检查并停止。
- worktree 推迟而非消除冲突：两张前沿票共享一个文件（消息目录、配置注册表、类型）时会撞（曾有 web/mobile 票给同一字符串起名 blockedSince/blockedOn）——要么加阻塞边串行，要么在共享笔记里钉死名字。
- GitHub 的 blocked-by 计数只在阻塞票**关闭**时下降（而票在运行末尾才关），运行中告诉编排者自己跟踪哪些票已合入集成分支来算前沿。
- 依赖 gitignored fixture/本地库/凭据的测试在 worktree 里会静默跳过并谎报绿——这类票让编排者在主 checkout 跑。
- 它不取代 Sandcastle 等确定性 AFK 循环（真正挂机场景确定性循环更快更省更可靠），它的价值是可旁观可转向。

---

## 六、Productivity Skills（生产力六件套）

### 6.1 /grill-me —— 无仓库的通用拷问

**一句话**：拿着一个松散想法采访你直到你能承诺执行。**无状态**：不写文件、不留工作区，唯一产出是更清晰的想法（在你自己脑子里）。不限于软件——商业决策、写作方向都能拷问。

**机制**：按**轮（round）提问，每轮问整个前沿**（前置已敲定的全部问题），绝不问依赖未听到答案的问题；典型一场 46 问分 4 轮。会话在前沿清空时结束，产出可整个交给 to-spec（同会话，别 clear）。

**两大纪律**：

1. **你拥有范围**：失败模式是被动的"同意同意同意"答完四十问，拿到一份你点头但没决策过的计划。要推回、要说范围漂移了、要敢答"我不知道"。
2. **可拷问与不可拷问**：能谈出来的问题就谈；谈不出来的（"长表单还是三页？""这交互该什么手感？"）停止拷问去 prototype，看完回来一行话回答。

**注意**：关掉 plan mode（它催着出计划，而你要它持续提问）；模型档次对此 skill 影响最大（拷问依赖模型对系统如何崩坏的内在知识），实现阶段倒可以换便宜模型；想一次一问就在全局 CLAUDE.md 写 "When grilling, ask one question at a time."；两百问说明范围太大，先拆再拷。

### 6.2 /handoff —— 跨会话/跨工具移交文档

**一句话**：把当前对话压缩成一份**移交文档**（单个 md 文件，写进系统临时目录而非工作区），供新 agent 读了接力。给你的是**可携带性**而非压缩——比听起来窄。

**仅四种触发**：换 harness（Claude → Codex）/ 换目录或仓库（原型目录最常见）/ 发给同事 / 中途分叉副任务（你继续主线程，第二个 agent 接走分叉）。

**带什么不带什么**：带活跃线程（在做什么、为什么、下一步）+ 建议技能段（下一个 agent 该用哪些 skill）；写文件前脱敏；**不带任何已写下的东西**——spec/计划/ADR/issue/提交/diff 一律以路径或 URL 引用，不复制（文件小、已定细节不产生两份漂移副本）。

**注意**：同 harness 同目录同任务收尾 → 用 /compact 别用这个；文件在临时目录（最常见抱怨），写完立刻要路径存好，跨会话/跨机器自己复制到持久位置；交给新 agent 用"读这个文件然后继续"，别把摘要内插进 `claude "<summary>"`（反引号/`$()` 会被 shell 静默截断）；最常被忽略的用法是**分叉**：原型往返（handoff 进原型会话、拿答案、handoff 回、原线程继续）就是为它设计的；文档只记 what 不记 why 是已知短板——传"下一会话是干嘛的"论点让它保留相关推理，警惕没验证过的断言被写成事实毒害下一个 agent。

### 6.3 /to-questionnaire —— 把问题变成给别人的问卷

**一句话**：把你一个人定不了的决策变成一份 Markdown 问卷，交给掌握缺失信息的那个唯一的人（异步填或会上过）。它拷问的是**投递**而非主题：主题不懂才要问别人，所以只问两件事——发给谁（角色/专长/关系，定语气和上下文量）、需要拿回什么（具体决策或事实，成为成品的核对清单）。

**问卷形态**（发现型问卷，因缺失的上下文在对方手里）：目的行点名依赖它的决策 + 给零背景者的简短上下文段 / 问题按最重要优先排序、主题分组（异步可能只有一轮机会）/ 一问一 idea 不复合、每问下带回答桩、易误读处附"为什么问这个" / 明确允许答"我不知道"（标记出的不确定远比自信的猜测有用）/ 收尾兜底问"有什么我们该问没问的"。

**注意**：它没有摄取阶段——用法是在 grilling 卡壳的**同一对话**里跑（上下文已在场，草稿能引用）；三人各持三分之一答案就连跑三次（一文档只对一人，无按角色路由）；问题不分支（静态文档，模型提前过多规划必然劣化）；只写文件不投递（贴 issue、进 Slack、发邮件、投屏都自己做）；答案是拿回来喂下一轮 grilling 的输入。

### 6.4 /teach —— 跨会话课程化学习

**一句话**：把运行目录变成常驻教学工作区，用一次次短小自足的 HTML 课程教一个主题。不信参数化知识：先找高信任资源记进 RESOURCES.md，每课带引用；**有状态**——使命、资源、课程、学习记录全部落盘为文件，下次会话从文件续课。

**目录结构**：MISSION.md（为什么学，一切之本，缺了先采访你补齐）/ RESOURCES.md（审核过的源，分 Knowledge 与 Wisdom 社区）/ lessons/*.html（编号课程）/ reference/*.html（速查表、算法、词汇表）/ learning-records/*.md（ADR 式"已 demonstrably 学会"记录，决定下节课教什么）/ assets/*（共享样式表等复用组件）/ NOTES.md（你的教学偏好）。

**教学法**：目标是**存储强度**（长期留存）而非**流利度**（当下回忆的错觉）；知识阶段难度是敌人（吃掉理解所需的工作记忆），技能阶段难度是工具（检索练习、间隔、交错）；按**最近发展区**选题；每课一个坐得住的长度、绑定使命、给一个可感知的赢、推荐一手源、链接兄弟课；课的短形式（语法表/算法/词汇表）进 reference/ 而非埋在课里；新组件一律写成 assets/ 复用件，共享样式表让所有课看起来像一门课。

**注意**：独立仓库是最佳归宿（可提交、团队共享），别在工作项目里跑；quiz 正确答案总在 A 位是已确认未修的 bug（33/33 复现，真修法是渲染时打乱的组件，答案字数已强制一致）；没有入学测评，第一课就明说你的知识底子和缺口，课跑偏当场纠正（纠正会变学习记录）；无间隔重复调度、无退出判据（要复习就直接说）；不限于代码（韩语、钢琴、棋盘设计、认证考试都有用户案例），代码域里"摸清陌生代码库/新团队技术栈"价值最大。

### 6.5 /wait-what —— 三行的"等等我没懂"

**一句话**：你没看懂上一条消息时输入它，agent 重新表述：补上你缺失的前提、平实英语、用 GLOSSARY.md 的项目词汇。skill 全文只有三行——这就是设计（反冗长的 skill 往往自己变得冗长，模型复制 skill 的长度而非其请求；单一精确的引导词足矣）。

**机制**：引导词是 **wait**——"简洁点"是对输出的指令（模型靠剪词服从，把你甩得更远），"wait，你把我搞丢了"是关于**听者状态**的表述，agent 会退回去解释。它说的是重新表述**那件事**而非"最后一条消息"——搞丢你的通常不止一段，agent 自己决定回退多远。风格基调用 ASD-STE100 简化技术英语，名词来自你的 GLOSSARY.md（没有也能用，只丢领域词那半）。

**信号**：发现自己开始略读（agent 用自造黑话、一句五个缩写、解释一个你没见过前提的决策）就用；根治方案是 grill-with-docs 提前建共同语言；可以在任何对话、任何 skill 中途连用两次而不劣化成电报腔。

### 6.6 /writing-for-agents —— 给 agent 读的文档怎么写

**一句话**：所有 agent 要读的文档（skill、AGENTS.md/CLAUDE.md、spec、运行时提示、README）的写作参考。格式不同，写法相同——同样的杠杆让 agent 每次跟住同一个**过程**。默认修法是删不是解释：让 agent 给 agent 写说明，它大部分字花在解释模型已知的东西上，每行都是 no-op（花上下文、不改行为）。

**两种负载**：**上下文负载**（常驻材料对窗口的占用：AGENTS.md 一行、skill 描述——无论是否触发每回合都花）与**认知负载**（你记住"哪些文档存在、何时取哪个"的成本——你是索引，别试图最小化它，这是人类能动性的价格）。想通这两负载，多数写作决策（拆不拆、内联还是披露、指还是推）都是同一笔交易。

**五个杠杆**：

1. **上下文指针**：上下文里持有的引用，指向上下文外材料并编码"何时取它"；skill 描述和 AGENTS.md 里点名文档的行是同一件事，指针的**措辞**（而非目标）决定 agent 跟随的可靠性。
2. **信息层级**：从文件内步骤到文件内参考再到指针后披露参考的阶梯；**渐进披露**就是把材料往阶梯下层移，让顶部好读。
3. **完成判据**：每步 done 条件的清晰与苛刻程度，及它引发的跑腿量；是防**过早完成**的护栏。
4. **引导词**：预训练里已有的紧凑概念（tight、red、tracer bullet），正文里引执行、指针里引触发。
5. **修剪**：单一事实源、相关性、逐句 no-op 测试，对重复/沉积/蔓延开刀。

**注意**：v1.1 由 writing-great-skills 更名而来，内容本就几乎不限于 skill（skill 专属机制在链接的 SKILL-MECHANICS.md）；让 agent 直接写会得到冗长稿——本参考的价值大头在**审稿**那一遍；agent 被要求"精简"时按长度优化（长度是它看得见的），no-op 测试查行为：删掉这行 agent 行为变没变？分歧靠跑文档解决不靠吵；CLAUDE.md 无条件进每个会话，十次才用一次的材料放指针后面。

---

## 七、Reference Skills（参考层五件套）

### 7.1 /pr —— PR 描述的形状

**一句话**：定义 PR 正文的形状：**Summary**（展示变更）+ **Evidence**（证明有效）+ **Merge Danger**（合并风险判定）。是格式参考不是工作流——不推分支不开 PR，只在 agent 写 PR 正文时给它形状。

**三段模板**：

1. **Summary**：一或多个小可视化（伪代码、调用树、组件树、文件树、Mermaid 图、塑形 diff 六选一，通常一个、偶尔几个、极少全上），配极简文字；reviewer 已经开着 diff，正文先给他看形状。
2. **Evidence**：前后对比。视觉变更且环境允许时截图最强；否则用"之前失败现在通过的那个确切测试"（写成伪代码）或变了 的控制台输出。光说"测试全绿"是主张不是证据。
3. **Merge Danger**：单向门还是双向门 + **爆炸半径**（错了会炸什么：布局位移、API 消费方、移动端适配）。门判定是引导性思想：把"这能合吗"从直觉变成 reviewer 可以反对的明确主张，并告诉他人类审查的力气花在哪（双向小半径略读，单向门慢读）。

**注意**：agent 自己的门判定别盲信（写变更的正是打分的那个，说"双向小半径"时最可疑；"回滚提交不能撤回已发出的批量邮件"——diff 常隐藏不可逆性）；确保 agent 面前有票/spec 而非只有 diff，并把仓库里永远算单向门的变更（schema 迁移、对外发布、删除类）写进它读得到的文档；与仓库自带 PR 模板两套指令会打架，在自己 agent 文档里裁决（如仓库模板打头、三段塞底下）；输出是 markdown 正文（终端里 Mermaid 不渲染是正常的）；不管评论分诊、不随 PR 演进自动更新（大改后让 agent 重写一遍，仍是这个形状）。

### 7.2 /codebase-design —— 深模块设计词汇表

**一句话**：固定你设计模块用的词：module、interface、depth、seam、adapter、leverage、locality，精确定义每一个、禁用松散替代词（component/service/API/boundary）。是**参考不是流程**：不跑循环、不产工件、不停下来问你。

**词汇表**：

| 术语 | 含义 | 禁说 |
| --- | --- | --- |
| Module（模块） | 任何有接口和实现的东西，刻意的规模无关（函数/类/包/跨层切片） | unit、component、service |
| Interface（接口） | 调用方正确使用所需知道的一切：类型签名 + 不变量、顺序约束、错误模式、必需配置、性能特征 | API、signature |
| Depth（深度） | 接口处的杠杆：调用方/测试每学一个单位接口能撬动多少行为。深=小接口大量行为；浅=接口几乎和实现一样复杂 | 无 |
| Seam（接缝） | Feathers 的术语：不改此处即可改变行为的地方；是接口的**位置**，放哪是独立于放什么的决策 | boundary |
| Adapter（适配器） | 在接缝处满足接口的具体之物；命名的是角色不是种类（内存 fake 和 Postgres 仓库都是 adapter） | 无 |
| Leverage（杠杆） | 调用方从深度获得的：每单位所学接口更多能力 | 无 |
| Locality（局部性） | 维护者从深度获得的：变更/bug/验证留在一处，一次修复覆盖所有调用方 | 无 |

（深度不采用 Ousterhout 的"实现行数/接口行数比"——该指标奖励注水实现；用"深度即杠杆"替代。）

**四原则**：

1. 深度是接口的属性不是实现的（深模块内部可以由可换小件构成，调用方看不见；可以有内部接缝供自测 + 一个外部接缝在接口处）。
2. **删除测试**：想象删掉模块——复杂度消失（它是直通层）还是散落到 N 个调用方（它在藏真复杂度）。
3. 接口即测试面：调用方和测试穿同一接缝；想测到接口**里面**去，说明模块形状不对。
4. 一个 adapter 是假想接缝，两个 adapter 才是真接缝；没有东西在接缝两边变化前别切接缝（单适配器接缝只是间接层）。

**两个按需加载的配套文件**：DEEPENING.md（把候选的依赖分四类：进程内/本地可替换/远程自有/真外部——类别决定深化后怎么跨接缝测试）；DESIGN-IT-TWICE.md（并行子代理产出 3+ 个结构性迥异的接口再按深度/局部性/接缝位置对比，源自 Ousterhout 的"设计两次"）。

**注意**：直接对它说"go"会烧十万 token 重设计你没让它碰的东西（它是参考没有驱动类 skill 的护栏，issue #449）——正确用法是让驱动 skill（grill-with-docs、improve-codebase-architecture、tdd）调它做词汇；TypeScript 里怎么**强制**深模块它不管（自答：类/IIFE 包裹、monorepo 包、dependency-cruiser 禁绕过 import）；它取代了 design-an-interface；不是文件结构约定（模块定义刻意规模无关）；DESIGN-IT-TWCE 的"Agent 工具"并行在无此工具的 harness 不干净。

### 7.3 /domain-modeling —— 领域词汇的锻造与落盘

**一句话**：设计过程中建立并锐化项目的统一语言：挑战与词汇表冲突的术语、要你用精确词替换含糊词、用具体场景测试关系直到边界精确。它是**主动**纪律——任何 skill 都能读 GLOSSARY.md 借词，这个 skill 用于你**正在改模型**的时候；术语敲定**当场**写入，而非结尾补一份。

**两个工件、两道门槛**：

|  | GLOSSARY.md | docs/adr/NNNN-slug.md |
| --- | --- | --- |
| 装 | 术语：一个东西**是**什么，一两句，弃用同义词列 *Avoid* | 一个决策 1-3 句：上下文、选择、理由 |
| 写入门槛 | 含糊词变成规范词 | **三条全中**：难逆转 + 缺上下文令人惊讶 + 真实权衡 |
| 写入时机 | 内联，敲定瞬间 | 提议而非默认 |
| 永不装 | 实现细节、spec、草稿、通用概念 | 本会话每个选择的日记 |

**交叉核对**：你陈述"某东西怎么工作"时它去查代码并指出矛盾（"你的代码取消的是整个 Order，但你刚说支持部分取消，哪个对？"），让语言和代码在改任何一方之前先当面对齐。它只交叉核对**代码和已提交的 GLOSSARY/ADR**，不搜 issue 跟踪器（团队在已关 issue 里吵定的命名它会当新问题重提，workaround：写进 docs/agents/domain.md）。

**注意**：

- GLOSSARY.md 膨胀（500/1000/3000 行）是最高频问题——它收进了实现细节和不达标决策；修法：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`，先瘦身再考虑 GLOSSARY-MAP.md 拆分（胖文件拆出几个胖文件）。
- v1.3 起由 CONTEXT.md 更名 GLOSSARY.md（"对 AI agent 来说一切都是 context"，名字必须自解释词汇表）；旧仓库重跑 setup 会 git mv。
- 棕地仓库想建词汇表：显式要（`/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md`），有用户被问 50+ 问题属正常。
- 一天的小项目跳过它；无人复核的 agent 自写词汇表比没有更糟（塞满自信断言被后续会话当真）。

### 7.4 /grilling —— 拷问原语（多数 skill 的引擎）

**一句话**：在行动之前拷打计划/决策/想法的采访循环。把主题映射成**设计树**（每个决策挂着依赖它的决策），逐分支采访直到没有假设处于未陈述状态。它是 grilling 家族唯一被模型自动触发的一环，通常由你敲的其他 skill 代为运行。

**三核心概念**：

1. **设计树**：主题的模型，决策及其下游决策。
2. **前沿（frontier）**：前置已全部敲定的决策集合——agent 现在能问的只有这些。
3. **轮（round）**：一次问完整个前沿并答完。同一轮的两个问题绝不互相依赖（依赖别人答案的问题属于后面的轮）；你的答案敲定决策、前沿外推、下一轮问新解锁的东西。典型 13 问落在大约 3 轮。

**问题格式**：编号 + 标题 + 正文 + 单独一行 `➡️` 带推荐答案——你可以按编号整轮回答（"1 是、2 选第二个、3 不行，原因是……"）。已知小坑：推荐有时反驳问题本身的措辞，此时回答推荐并说明即可。

**事实与决策的分工**：事实是 skill 自己的活——前沿问题需要环境能定的事实时，派子代理去查而不是问你，轮不等待研究、只有依赖它的问题等。决策是你的，agent 必须等——自己答自己的决策题即违反本 skill。会话在前沿清空时结束，agent 等你确认共识后才动手。

**注意**：想一次一问，全局 CLAUDE.md 加 "When grilling, ask one question at a time."（读得慢/第二语言/靠顺序聚焦的用户这是受支持的设置）；前沿由 agent 判断而非图计算，可能事后发现一轮内两问其实有依赖——告诉它，下一轮重开受影响分支；弱模型会跳过确认门直接开建，修法是 AGENTS.md 写"未经许可不得实现"；grill-me 单独装了没反应是因为它本体只有一行（需同时装 grilling）；grill-with-docs 没加载 grilling 是跨 harness 未修的真 bug（症状：一口气全问、无推荐——直接问 agent 装了哪些 skill 通常能救回）。

### 7.5 /tdd —— 红绿循环规则

**一句话**：测试先行地建特性/修 bug：一个失败测试 → 恰好够让它通过的代码 → 下一个行为。承载让这个循环产出值得保留的测试的标准：什么是好测试、测试放哪、mock 为什么用、三大反模式。**未约定的接缝上绝不写测试**——任何测试存在之前，先点名要测的公共边界并停下等你确认。

**三核心术语**：

1. **红绿（Red-green）**：写失败测试再写恰好够的代码，不为下下个测试写代码。**没有重构阶段**（2026 年 6 月移除——agent 几乎从不执行它，且实现与审查分会话效果更好；重构归 code-review）。
2. **垂直切片**：一次一个接缝一个测试 + 最小实现；第一圈是**示踪弹**（单路径端到端打通）。反面是水平切片（先全部测试再全部实现）——批量写的测试验证的是**想象中的**行为。
3. **预先约定的接缝**：不改此处即可观察行为的公共边界；规则无例外，未确认接缝不落测试。全链路里接缝在 to-spec 提前约定，单独调用时它直接问你。

**三大反模式**：

| 反模式 | 识别特征 |
| --- | --- |
| 实现耦合 | 重命名内部函数测试就挂（行为没变）；mock 了内部协作者、断言调用次数、用数据库查询验证而非用接口 |
| 同义反复 | 期望值按代码同款算法算出，构造性通过；期望值必须来自别处：已知良好的字面量、算过的例子、spec |
| 水平切片 | 一批测试先于任何实现落地 |

**Mock 纪律**：只 mock 系统边界（外部 API、时间、随机性，有时含文件系统/数据库）；永不 mock 自己的模块。

**注意**：描述仍写"red-green-refactor"但正文已无 refactor（issue #589 未修，触发短语保留是刻意的）；"选接缝"提示只报名字不带取舍是最常见摩擦（issue #607）——回答前主动要各接缝的"漏什么/贵多少"；agent 偶尔先写实现再补测试是接受的（更严格的措辞收益甚微，循环整体仍更优，关键切片盯着跑）；浏览器/E2E 测试别先行（红绿反馈环在慢测试上不再划算，CLAUDE.md 写明"浏览器测试在行为可用之后"）；配置/接线/胶水/纯 CRUD 委派类变更不适合本循环（无独立事实源可断言，写了就是同义反复反模式的另一条来路——值不值得跑循环目前你自己判断）；对单票运行时它看不到兄弟票，spec 陪着票给能缓解。

---

## 八、组合用法速查

### 8.1 按情境选 skill

| 你的情境 | 用 |
| --- | --- |
| 有个想法，不知道从哪开始 | ask-matt 或 grill-me |
| 在代码库里，单会话能做完的计划 | grill-with-docs |
| 太大装进一个会话（绿地/大特性） | wayfinder |
| 谈完了，工作跨多个会话 | to-spec → to-tickets |
| 谈完了，一个会话装得下 | implement 直接上 |
| 一张张票建 | implement（一票一会话） |
| 整个 spec 一趟并行建成 | implement-spec |
| 东西坏了不知道为什么 | diagnosing-bugs |
| 别人报来的 bug/请求 | triage |
| 一个"该长什么样"的问题谈不拢 | prototype |
| 决策卡在别人脑子里 | to-questionnaire |
| 需要外部事实（API 行为、版本声明） | research |
| 代码库结构在腐化 | improve-codebase-architecture |
| 要走一遍手工配置流程 | wizard |
| 会话难看懂/被黑话淹没 | wait-what |
| 要系统学一个主题 | teach |
| 换工具/换目录/交同事/分叉 | handoff |
| 给 agent 写任何文档 | writing-for-agents |
| 模块形状设计词汇 | codebase-design |
| 领域词汇锻造 | domain-modeling |

### 8.2 阶段边界的五个选项（顺序即优先级）

1. **Continue**：下一阶段需要上一阶段原文，或还有余量——唯一保持一手上下文的选项，先排除它。
2. **/clear**：身后全部可弃。最便宜，错了不可逆。
3. **/handoff**：有东西要移动（新 harness、新目录、同事、中途分叉）。
4. **Subagent**：任务足够窄可挂机跑。
5. **/compact**：以上皆非。默认落点。

### 8.3 关键依赖关系

- grill-with-docs = grilling + domain-modeling（两个都要装）
- grill-me = grilling（一行委托）
- triage 调 grilling + domain-modeling
- improve-codebase-architecture 调 codebase-design + grilling + domain-modeling
- implement / implement-spec 调 tdd + code-review
- tdd 调 codebase-design
- to-spec / to-tickets / implement-spec / wayfinder / triage 依赖 setup-matt-pocock-skills 配好的跟踪器
- retro 加载 writing-for-agents 再动引导文件
- pr 是模型自动触发（agent 写 PR 正文即用）
- code-review / diagnosing-bugs / prototype / research / wizard / codebase-design / domain-modeling / grilling / writing-for-agents 支持模型自动触发；其余多为用户敲斜杠命令触发（带 disable-model-invocation）

---

## 九、上手建议（面向新用户）

1. **装法**：Claude Code 用户可 `claude plugins install mattpocock-skills` 全量托管；想按需挑选、可本地编辑的用 `npx skills@latest add mattpocock/skills`。
2. **第一次跑**：在仓库里先 `/setup-matt-pocock-skills`（一次即可），再 `/ask-matt` 描述情境拿路由。
3. **最小可用子集**：grill-with-docs（含 grilling、domain-modeling）+ implement（含 tdd、code-review），即"谈清楚 → 建出来 → 审一遍"闭环。
4. **别踩的坑**：单会话装得下的工作别硬走 to-spec/to-tickets（多付一次综合步骤还引入漂移面）；implement 不关票不勾验收框；从 to-spec 到 to-tickets 别 clear；并行 implement 别共用一个 checkout。
5. **自定义的正确姿势**：改 skill 文件会被 `npx skills update` 覆盖（插件安装只读），长期行为写进自己的 CLAUDE.md/AGENTS.md 或在调用语里说。

---

*文档整理自 aihero.dev/skills 官方 27 个 skill 详情页（What it does / When to reach for it / Common questions / It's working if / Where it fits 各节），全部信息以官方页面为准。*
